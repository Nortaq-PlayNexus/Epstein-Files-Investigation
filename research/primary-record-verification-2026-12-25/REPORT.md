# Primary-record verification and legal-status update — 25 December 2026

**Research date:** 25 December 2026  
**Repository base:** `main` at `8d968316d78dad246c2704470b8a574c19e79a98` plus the unmerged branch `research/five-priority-evidence-audit-2026-12-21` (15 commits). This report is the base for branch `research/primary-record-verification-2026-12-25`.  
**Status:** Primary-record verification pass. Resolves two named retrieval leads, adds three records to the 2016 ticket chain, corrects several prior findings, and updates the Phang / EFTA II litigation status. It does not accuse any person of wrongdoing.

**Method.** Original DOJ PDFs were downloaded directly from `justice.gov` on 25 December 2026 (the public Epstein Library age-verification cookie `justiceGovAgeVerified=true` is set client-side by the Library's own script), SHA-256 hashed, and inspected with PyMuPDF (extracted text plus page-image renders where a fact depends on layout/OCR). Court filings and legislative text were retrieved from CourtListener RECAP storage and official sites. Redactions were not reversed; no private individual was contacted; no FOIA or court filing was submitted. File hashes and byte counts for every source cited here are in `SOURCE_HASHES.csv`.

---

## 1. Results at a glance

| Item | Prior status | Result of this pass |
|---|---|---|
| **EFTA02042595** (“Beyonce” mention listed by a third-party index) | Retrieval lead only (Beyoncé report §19.3) | **Resolved.** Dataset 10, 1 page: calendar alert “Alert - Beyoncé tickets”, Sep 22, 2016, 7:00 AM, ref EFTA_R1_00570807. Same ticket chain; not contact evidence. |
| **EFTA01772946** (GoldenEye / Beyoncé / Jay-Z text) | Retrieval lead only (§19.4) | **Resolved.** Dataset 10, 6 pages: ASMALLWORLD/Jetsetter promotional newsletter, Feb 29, 2012, to jeeproject@yahoo.com. The GoldenEye passage is marketing copy (“recent guests”), not a visit or contact record. |
| **EFTA02042383** Ticketmaster order | Quoted as three tickets; report described “premium floor-adjacent” seats and earlier draft quoted Section 8 / Section 5 options | **Corrected/detailed.** Actual order #2000-0038-3791-3390-9, Account #1-36251: **Section 117, Row 24, Seats 1–3**, MetLife Stadium, Fri Oct 7, 2016 7:30 PM. Section 8 Row 3 and Section 5 Row I were quoted options only. |
| **EFTA02042434 / EFTA02042431** | Not cited | **Added.** Initial redacted request for “tickets to Beyonce concert” (Sep 21, 2016 5:03 PM; reply Sep 22, 1:11:56 AM “sure I will investigate...”) and Groff's 2:56:53 PM print reminder. |
| **EFTA00437376** Oct 8 email | Report attributed “Was an amazing show!” to this email | **Corrected/detailed.** Visible body is “Thank you so much Les!” Quoted chain shows Oct 7, 2016 8:31 PM “Username?” and Groff's password message. Attachments IMG_8462.JPG and IMG_8430.JPG are named in the header but **not embedded** in the PDF. No “amazing show” line in this document. |
| **EFTA00317557 p.3** “Bony/Berry Josephson (1” | OCR “(1” possibly a ticket count | **Resolved.** The “(1” is an opening parenthesis followed by a redaction block. The scan reads “TBD Barry Josephson ( [redacted] )” and “(7:30pm [redacted] to go see Beyonce Concert at Met Life Stadium, East Rutherford, NJ)”. |
| **EFTA02040439** “amazing beyond belief” | Report §28.1 read it as a dinner response | **Corrected.** It replies to “WELCOME BACK! Hope your trip was amazing beyond belief!” (10:00 AM) about the recipient's trip; the dinner had not happened yet. |
| **EFTA01648916** July 30 attachment | Five-priority supplement: “Same July XLSX reportedly re-sent” | **Corrected.** The visible attachment is `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx` (multi-case filename), not the July 22 `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx`. Treat as a separate multi-case workbook candidate. |
| **EFTA00095751** 3501.045 schedule table | Supplement cited “page 7”; listed -003 as 24 July 2019; stated -014/-015 “produced to defence 12 April 2021” | **Corrected from the page image.** Table is on **PDF p.8** (page stamp **EFTA00095758**). Dates: -001 2019.07.24; -002 2019.07.24; **-003 2019.08.07**; -004 2019.08.07; -005 2019.08.20; -006 2019.08.20; -007 2019.10.16; -008–-010 photographs; -011 2019.07.31; -012 2019.10.29; -013 2019.07.10; -014 2019.07.10; -015 2019.07.19. Produced-to-defence: **-011/-012 = 2021.07.23; -013/-014/-015 = 2021.10.11**; -001–-010 = 2021.04.12. |
| **EFTA01684300** “altered after release” banner | Reported by researcher | **Not reproduced.** Direct DOJ download (166 pages, SHA-256 `33f46160…151187`) has no such banner in extracted text or on page 1. Retain as an unverified version-comparison lead. |
| **EFTA00158500** Serial 377 mapping | Correction note internally contradicted itself (“must not assign” vs “assign”) | **Reconciled to one position:** strong/probable **candidate** for Serial 377, not a confirmed assignment. Page image confirms date of entry 03/31/2020, investigation 02/27/2020, file 50D-NY-3027571, 14 pages, p.14 denial wording. |
| **EFTA02005028** (“recover full scan”) | Snippet did not name sender/recipient | **Resolved as to page contents.** Mike Sitrick to Epstein, cc Tony Knight and Brian Glicklich, Mar 12, 2011; proposes a leaked “video statement”; draft script is named as attached but is not in the PDF. No broadcaster or participant named. |
| **Phang / EFTA II litigation** | Watch-list items only (21 Dec) | **Updated to 25 Dec:** D.C. Circuit consolidation order (Dec 1), DOJ status report (Dec 10), EFTA II enacted Dec 17, Garcia letter (Dec 24 deadline), McGee v. DOJ (with Dec 22 motion to expedite), Bensky v. Blanche, Oklahoma v. Blanche, California AG letter. |

---

## 2. Beyoncé / 2016 Formation World Tour ticket chain

### 2.1 Resolved lead EFTA02042595

**EFTA02042595** — Dataset 10, 1 page, 12,218 bytes, SHA-256 `d05a2dbe1ad2f21440b3c7bd00621a3b122e77705aca95e3bb53e8d8b4f14817`.

Page image/text: `To: [redacted]`; `From: [redacted]`; `Subject: Alert - Beyoncé tickets`; `September 22, 2016 7:00 AM : Beyoncé tickets`; original stamp `EFTA_R1_00570807`. It is the same kind of calendar alert as EFTA02042296 (Dataset 10, 1 page, 12,076 bytes, SHA-256 `4285dabf3d037407920d2bf5a174b4d0b28b3e2be392f77267f626383a89d7ca`; “Alert - Beyonce tickets”; September 21, 2016 7:00 PM; EFTA_R1_00570027). Neither identifies attendees or shows contact with the artist.

The third-party index entry that prompted the lead (Section 19.3) is therefore explained: the document is an administrative calendar alert inside the same September 2016 ticket-purchasing chain.

### 2.2 Resolved lead EFTA01772946

**EFTA01772946** — Dataset 10, 6 pages, 449,065 bytes, SHA-256 `15f4af0dee159464c04796196bcf28f95db30e1398177ca7bc902703d43511ab`.

The document is an ASMALLWORLD/Jetsetter marketing email: `From: ASMALLWORLD <ASMALLWORLD@travel.asmallworld.net>`; `Sent: Wednesday, February 29, 2012 3:05 PM`; `To: jeeproject@yahoo.com`; `Subject: ASW Travel Deals: New York, Jamaica, Maldives, Mexico and More`. The GoldenEye passage on page 1 reads:

> “Then wear your bounty to GoldenEye in Jamaica, a Jetsetter staff favorite and celeb honey pot, with Beyonce and Jay Z, Kate Moss and Grace Kelly among the recent guests. Or for a more chilled vibe, head to sister property Strawberry Hill in the Blue Mountains...”
> — EFTA01772946 p.1, advertorial section “Shop New York, Wear to Jamaica”, February 29, 2012.

**What this is:** promotional copy for a resort and travel-sales links. The “recent guests” line is the newsletter's own marketing claim; the document contains no booking record, guest manifest, dates of any listed person's stay, or personal communication from Beyoncé, Jay-Z, Kate Moss or Grace Kelly. **What this is not:** evidence that any named person visited GoldenEye with Epstein, travelled with him, met him, or knew him. The recipient `jeeproject@yahoo.com` is a mailbox address shown in the released record; no further inference about the mailbox user is needed for this finding.

### 2.3 The 2016 ticket chain — primary records and exact details

All items below are Dataset 10 except EFTA00437376 (Dataset 9). Times are reproduced as printed; not every header displays a timezone.

| # | Record | Date/time printed | What it says / contains |
|---|---|---|---|
| 1 | **EFTA02042434** (1 p., 24,353 B, SHA-256 `e71b4426…a71a5293`) | Sent `Thu 9/22/2016 1:11:56 AM`; quoting `Sep 21, 2016, at 5:03 PM` | From/To redacted. Subject: “Re: Beyonce October 7th”. Reply: “sure I will investigate...”. Quoted message: “Hello [redacted] Could you please get me, [redacted] tickets to Beyonce concert please?” followed by a Ticketmaster artist link (`.../Beyonce-tickets/artist/894191`). |
| 2 | **EFTA02042296** (1 p., 12,076 B) | Sep 21, 2016 7:00 PM | Calendar alert “Alert - Beyonce tickets”; EFTA_R1_00570027. |
| 3 | **EFTA02042595** (1 p., 12,218 B) | Sep 22, 2016 7:00 AM | Calendar alert “Alert - Beyoncé tickets”; EFTA_R1_00570807. |
| 4 | **EFTA02042383** (2 pp., 161,746 B, SHA-256 `4b3064a5…52e8d4b8`) | Ticketmaster email: September 22, 2016 at 10:45:01 AM EDT. Reply header: `Thur 9/22/2016 2:51:40 PM` | “Re: Your Ticketmaster Order for Beyonce: The Formation World Tour”. Cc: Bella Klein. “Here you go! Have fun!”; reply “Amazing!! Thank you!”. Order Confirmation: Order #2000-0038-3791-3390-9; Account #1-36251; Beyoncé: The Formation World Tour; MetLife Stadium, East Rutherford, New Jersey; Fri, Oct. 7, 2016 07:30 PM; **Section 117, Row 24, Seat 1 / Seat 2 / Seat 3**; Print-at-Home; “This email is NOT your ticket.” |
| 5 | **EFTA02042431** (2 pp., 171,293 B, SHA-256 `d79e6ef7…e1fead1c`) | `Thur 9/22/2016 2:56:53 PM` | “Be sure to print your tickets! the email is not the ticket..must print them!” quoting the same order and “Amazing!! Thank you!”. Same transaction, not a second purchase. |
| 6 | **EFTA02041031** (2 pp., 116,965 B, SHA-256 `52746a8a…bc03f31f`) | Sent Wed 10/5/2016 8:00:46 PM | Groff schedule “Schedule oct 5-9,2016” to Epstein. Oct 5 reminder: “Check in w/Barry Josephson re a visit tomorrow, Oct. 7”. Fri Oct 7 entry includes “TBD Barry Josephson (7:30p… go see Beyonce Concert at Met Life Stadium, East Rutherford…”. |
| 7 | **EFTA02041071** (2 pp., 71,953 B, SHA-256 `efa991ff…2a14731`) | Oct 6, 2016: 7:44 AM; 8:43 AM; 9:22 AM; 2:54:31 PM | Groff asks if Barry Josephson can visit Epstein's home “tomorrow, Friday Oct 7?!”; Josephson: “I had confirmed dinner at Jeffery's tonight at 7:30... For sure I can come by at that time even if no dinner”; Groff: “if possible to arrive a bit earlier that would be super...maybe 7:15pm? I believe others are coming around 7/7:15...”; Josephson: “Great! I'll be there:)”. |
| 8 | **EFTA02040439** (2 pp., 106,412 B, SHA-256 `bf90730e…7b0ce6f3f5`) | Oct 6, 2016: 10:00 AM; 12:40 PM; 4:41:19 PM | From Groff; Cc Karyna Shuliak. Forwarded at 4:41 PM with “awesome!!!”. 10:00 AM: “WELCOME BACK! Hope your trip was amazing beyond belief! Jeffrey would like the two of you to organize the dinner tonight at 7ish... Guests now include: Jeffrey / Woody / Soon Yi / Robert Kuhn / Barry Josephson / Please confirm receipt once you wake up!! thanks, Lesley”. An earlier 9:57:57 AM message from Epstein: “karyna and …”. 12:40 PM reply: “It was so amazing beyond belief! A Thank you Lesley! Karina give me a call when you have a moment so we can discuss :)”. The “amazing beyond belief” reply responds to the “trip” welcome-back line, not to the dinner. |
| 9 | **EFTA00317557** (3 pp., 113,972 B, SHA-256 `d9c6a38f…7b3099b`) | 3-page schedule email (Oct 5, 2016) | PDF p.3 (page stamp **EFTA00317559**): “TBD Barry Josephson ( [redacted] )” followed by “(7:30pm [redacted] to go see Beyonce Concert at Met Life Stadium, East Rutherford, NJ)”. |
| 10 | **EFTA00638804** (1 p., 31,403 B, SHA-256 `e96c0503…dea921d`) | Wed, 28 Sep 2016 14:28:07 +0000 | Subject “Robert Kuhn”. Fri Oct 7 schedule: “2:00pm Appt w/Robert Kuhn”; “TBD Bony Josephson (7:30pm … to go see Beyonce Concert at Met Life Stadium, East Rutherford, NJ)”. |
| 11 | **EFTA00437376** (2 pp., 82,756 B, SHA-256 `c8e31182…af27759`) | `Sat, 08 Oct 2016 21:40:38 +0000`; quoted Oct 7, 2016 8:31 PM; Ticketmaster Sep 22, 2016 10:45:01 AM EDT | From/To redacted; “Re: Your Ticketmaster Order for Beyoncé: The Formation World Tour”; `Attachments: IMG_8462.JPG; IMG_8430.JPG`; body “Thank you so much Les!”. Quoted: “On Oct 7, 2016, at 8:31 PM, [redacted] wrote: Username?”; “On Friday, October 7, 2016, [redacted] Groff wrote: password is: [ticket-account password shown in record]”; a later quoted line reads “my email address [redacted]”; then the full forwarded Sep 22 Ticketmaster confirmation. **No embedded attachment files** in the PDF (2 page-scan images only). |

**What the new records add.** The documentary sequence now has a clear start: a redacted requester asked for “tickets to Beyonce concert” at 5:03 PM on September 21; the reply “sure I will investigate...” was sent at 1:11:56 AM on September 22; two calendar alerts bracket the next morning; the Ticketmaster order was placed at 10:45:01 AM EDT on September 22; it was forwarded “Here you go! Have fun!”, acknowledged “Amazing!! Thank you!”, and followed by Groff's print reminder at 2:56:53 PM. On October 7 at 8:31 PM a quoted message asks for the username and Groff supplies the ticket-account password; on October 8 at 21:40 UTC the redacted recipient thanks “Les” and references two JPG attachments. This supports a purchase-and-delivery chain to a redacted recipient; it does **not** identify who used the tickets, whether Epstein attended, whether Barry Josephson attended, what the two JPG attachments depict, the identity of the requester/recipient, or any contact by anyone in the chain with Beyoncé or her representatives.

**On “premium floor-adjacent seats.”** Section 86 of the existing report described “three premium floor-adjacent seats were approved.” The order itself reads Section 117, Row 24, Seats 1–3; the quoted alternatives on September 22 were Section 8 Row 3 seats 4–6 ($355 each) and Section 5 Row I seats 1–3 ($1,745 each). The report should not characterize the actual seats as “floor-adjacent” without an independent seating chart; the verified fact is only the section/row/seat numbers and prices quoted for the alternatives. The earlier EVIDENCE_INDEX line that mixed the quoted options into the order row has been corrected in place.

**Attendance.** Nothing in these records verifies attendance. The October 10 “Only Karyna came with him” / “Karyna went” messages remain about the October 9 Little St. James flight (EFTA00437385–386) per Section 98. The October 7 Hanson thread remains an intent clue only (Section 99).

### 2.4 Attachment status: IMG_8462.JPG and IMG_8430.JPG

The header of EFTA00437376 page 1 names `IMG_8462.JPG; IMG_8430.JPG`. PyMuPDF reports no embedded files in the PDF; the only images are the two page-scan images. The two attachment files were not found elsewhere in the downloaded set or via a web search. They remain an open retrieval target. They should not be described as concert photographs or ticket screenshots until obtained and inspected.

### 2.5 Other leads checked and resolved

- **EFTA02005028** (Dataset 10; 1 page; 44,395 bytes; SHA-256 `92ef0b3f…c07fe0c43`): From Mike Sitrick; To Jeffrey Epstein (jeevacation@gmail.com); Cc Tony Knight, Brian Glicklich; Sent Sat 3/12/2011 2:21:56 AM; Subject “TV interview video statement docx”. Body: “Jeffrey / I think purchasing TV time and broadcasting a staged interview would not work. It wouldn't have the credibility we want or need. However, I do think if you did a video to friends and business associates and we leaked it to the media and then had ‘someone’ post it on You Tube or somewhere, that would work. The media would believe they were getting a private document. A suggested draft script is attached. / Mike”. No broadcaster or participant is named. The draft script attachment is not embedded/included. The earlier action “Recover the full EFTA02005028 scan and attachments; the indexed snippet may omit broadcaster or participant names” is partially resolved: the released page names no broadcaster or participant; the attachment remains missing.
- **EFTA01166391** (Dataset 9; 2 pages; 54,859 bytes; SHA-256 `e4f644f8…8088b0786`): From Richard Kahn to Jeffrey Epstein; Date Tue, 28 Jun 2011 20:48:24 +0000; Subject “re: Peggy Siegal”; `Attachments: PSI1103JEpsteinVeniceFiltn22June.pdf; PSI_1102_HBRK_StBartBalance.pdf`. Body: “Attached is email with invoices from all clients. Total billed thru June 22, 2011 was $591,378 (that did not include $33,000 billed and unpaid for HBRK) … HBRK has paid $50,000 in 2011 (25k on 1/20/2011 and 25k on 3/29/2011)”. It quotes Deanna Romeo (waggingtail entertainment limited), June 22, 2011 12:52:28 PM EDT, “Invoice for Venice Film Festival … labeled it for ‘PR Services’ … We will have to pre-pay for the trip … also re-sent the remaining balance for Peggy's St. Barts trip.” Neither invoice PDF is embedded in the released 2-page PDF; both remain retrieval targets. The figures are gross amounts billed (Kahn's summary), not proof of payment to Siegal.

---

## 3. FBI case-index workbook family — primary verification

The six EFTA references identified on the five-priority branch were downloaded and inspected. None contains an embedded native XLSX/ZIP/DOCX attachment.

| EFTA | Dataset/pages/bytes/SHA-256 | Date/time and subject as printed | Attachment name(s) as printed |
|---|---|---|---|
| **EFTA01684202** | DS10; 1 p.; 82,921 B; `e2aa52a1…d44fe72` | Internal chain dated Wednesday, March 12, 2025 5:37 PM; “50D, 72, 31E, 90A, 90C, 9A Case Indexes for cases related to Epstein” | “Case Index - 50D 72 31E 90A 90C9A - REDACTED…” and “Case Index - 50D 72 31E 90A 90C9A - UNREDACTED.xlsx” (OCR/display partial). Covers SOD-NY-3027571, 72-MM-113327, 31E-MM-108062, 90A-NY-3151227, 90C-NY-3154599, 9A-NY-3144791. |
| **EFTA01684203** | DS10; 3 pp.; 191,113 B; `df1fc0ad…39844d74b` | Thread: “Here is an updated version of the case index, which includes 72 and 31E cases.” | Redacted and unredacted case-index attachments (multi-case names; partially obscured in scan). |
| **EFTA01649038** | DS10; 1 p.; 22,910 B; `19f4c682…2c11f70936` | Sun, 16 Mar 2025 19:01:20 +0000; From `dropbox@ic.fbi.gov`; Subject “Downdraft file Case Index - 50D 72 31 E 90A 90C9A - UNREDACTED.zip is attached to this Email.” | `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.zip` |
| **EFTA00164566** | DS9; 1 p.; 24,102 B; `41d776f5…6061cc8c` | Sun, 16 Mar 2025 21:48:27 +0000; Subject “NY Case Summary and Summary of Serials 1-240 with Attached Index” | `50D_Case_Summary_with_Production_of_1_to_240.docx`; `Serials_1-240_Index_v.1_(002).docx` |
| **EFTA00161528** | DS9; 1 p.; 39,466 B; `b1acc217…8fc7f98aee26` | Tue, 22 Jul 2025 23:45:46 +0000; Subject “Fw: Names in JE file” | **`Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx`** |
| **EFTA01648916** | DS10; 1 p.; 15,493 B; `0a82221a…e0a93d27754` | Wed, 30 Jul 2025 20:46:49 +0000; Subject “Case Index - Epstein” | **`Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx`** — **not** “Updated_Case_Index_-_50D-NY3027571…” |

**Key correction — EFTA01648916.** Page-image and text review show that EFTA01648916's attachment is the multi-case `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx`. It is not the July 22 single-case `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx`. The five-priority supplement's table entry “Same July XLSX reportedly re-sent” is therefore not supported by the visible attachment filename and has been corrected in place. Whether the July 30 file is byte-identical to the March 2025 multi-case index (or a revised version) can only be resolved from the native files/hashes.

**EFTA00161528 content (page image verified).** Five highlighted names (“*Highlighted contains salacious information”): Donald Trump, Prince Andrew, Jes Staley, Leon Black, Glen Dubin, Harvey Weinstein. The list continues with Bill Clinton, Alan Dershowitz, David Copperfield, Les Wexner, Jean Luc Brunel, Naomi Campbell, Chris Tucker, Larry Summers, Kevin Spacey, Didier, Bill Gates. “No hit”: Adnan Khashoggi, Reid Hoffman, Piers Morgan. The parenthetical for Donald Trump reads “(one identified victim claimed abuse by Trump but ultimately refused to cooperate)”. A “positive case hit” is an index result, not a finding of wrongdoing; the workbook itself remains unrecovered.

**EFTA01684202 content.** The author explains that, not having been given a list of names to redact, “all names, phone numbers, DOBs, and email addresses were redacted, except for those relating to Jeffrey Epstein and Ghislaine Maxwell. Attorney names and other organization names were also redacted. Sensitive law enforcement techniques were also redacted.” This is a description of the redaction process for the redacted twin; it does not establish what the unredacted workbook says about any individual.

**Search terms amendment.** The FOIA draft/supplement should use the exact visible filenames: `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx` (July 22), `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx` (July 30 and likely March), `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.zip`, and the two DOCX filenames. These are at least four distinct attachment filename families across six references.

---

## 4. 3501.045 index, notes residual and Serial 377

### 4.1 EFTA00095751 PDF p.8 — verified 3501.045 table

The 3501.045 table is on **PDF page 8** of EFTA00095751 (63-page file; 3,765,148 bytes; SHA-256 `31d6a498…4b2af510`); the page footer stamp is **EFTA00095758**. (PDF page 7 / stamp EFTA00095757 ends with 3501.044.) The page image reads:

| Sub-serial | Date | Description | Produced to Defense |
|---|---|---|---|
| 3501.045-001 | 2019.07.24 | Interview 302 | 2021.04.12 |
| 3501.045-002 | 2019.07.24 | Interview Notes | 2021.04.12 |
| 3501.045-003 | **2019.08.07** | Interview 302 | 2021.04.12 |
| 3501.045-004 | 2019.08.07 | Interview Notes | 2021.04.12 |
| 3501.045-005 | 2019.08.20 | Interview 302 | 2021.04.12 |
| 3501.045-006 | 2019.08.20 | Interview Notes | 2021.04.12 |
| 3501.045-007 | 2019.10.16 | Interview 302 | 2021.04.12 |
| 3501.045-008 | — | Photograph | 2021.04.12 |
| 3501.045-009 | — | Photograph | 2021.04.12 |
| 3501.045-010 | — | Photograph | 2021.04.12 |
| 3501.045-011 | 2019.07.31 | FBI intake report | **2021.07.23** |
| 3501.045-012 | 2019.10.29 | FBI intake report | **2021.07.23** |
| 3501.045-013 | 2019.07.10 | FBI report | **2021.10.11** |
| 3501.045-014 | 2019.07.10 | Law enforcement report | **2021.10.11** |
| 3501.045-015 | 2019.07.19 | License records | **2021.10.11** |

The redacted names appear in the Attorney column and descriptions; the transcript above intentionally omits them. The extracted text layer of this page is heavily OCR-corrupted (e.g., dates read as `2019.0307`, `2019.08.20` partial), which is why the page image controls.

**Corrections to the 21 December supplement:**
1. Page locator: **p.8 / EFTA00095758**, not p.7 / EFTA00095751.
2. **-003 event date is 2019.08.07**, not 24 July 2019 (the earlier list made -003 the same date as -001/-002 and assigned -004 to 7 August; both -003 and -004 are 7 August). -002 remains 2019.07.24.
3. **-011/-012 produced-to-defence = 2021.07.23; -013/-014/-015 = 2021.10.11.** The earlier supplement's “Correction” stating all four -012 through -015 are 2021.04.12 misread the far-right column; its original October 2021 date for -013–-015 was correct. The -001–-010 block is 2021.04.12.
4. The “12 April 2021” defence-production date is therefore restored to **11 October 2021** for -014/-015 in the supplement and FOIA drafts.

The “Produced to Defense” column is a defence-production notation only; it does not establish public release (see also Section 22 of the supplement, which remains unreproduced here).

### 4.2 EFTA01684300 — no banner reproduced

Direct DOJ download: 166 pages, 6,159,778 bytes, SHA-256 `33f461604c0703de5d7f5a740b81587f1e68e2077213b405830e3ba4bc151187`. Extracted text contains no “altered after release” string (the only “alter” hit is part of a witness word on p.32). Page 1 image shows the header “Serial Re… 50D-NY-3027571” with serials 702 down to 659 and standard FBI-serial columns (Date, Type, Author, Title, Synopsis). No banner appears on page 1. The reported banner may exist in a different capture/version; this pass cannot confirm it. Treat the banner as **reported, not reproduced**, and do not state it as an established property of the official PDF. The file's hash is recorded so any future version can be compared.

### 4.3 EFTA00158500 and Serial 377 — consistency fix

Primary-record checks:
- **EFTA00158500** (DS9; 14 pp.; 822,433 B; SHA-256 `ba19a691…29450998`): PDF p.1 prints `Date of entry 03/31/2020`, `Investigation on 02/27/2020`, `File # 50D-NY-3027571`, `Date drafted 03/02/2020`, “-1 of 14-”. PDF p.12 mentions the Interlochen summer camp. PDF p.14 records the question about “a DONALD TRUMP allegation of sexual abuse” and the interviewee's denial; the surrounding names are redacted and are not reproduced here.
- **EFTA00158480** (DS9; 2 pp.; 111,497 B; SHA-256 `76329e20…9ca6faab2`): p.1 text states she originally met Epstein and Maxwell at “summer camp in Interlochen Michigan”; the text layer shows date of entry `11/26/2019`.
- **EFTA00091903** (DS9; 1 p.; 23,423 B; SHA-256 `fed3ca47…88066a7f0`): Apr 23, 2020 email “FW: 302s (3 of 3)”; its attachment list includes `050D-NY-3027571_0000374.pdf` through `..._0000377.pdf`, plus 369, 372, 373, 379; the forwarded text says “this is email 3 of 3… interview is in this batch. It ends in 377.”
- **EFTA01731021** (DS10; 176 pp.; 16,628,964 B; SHA-256 `9f2982dd…fab16cc691`): PDF p.23 (stamp EFTA01731043) lists serial 377 as “FD-302 Investigative Information / Potential Testimony” with “Both Digital and Physical Attachment”; PDF p.155 (stamp EFTA01731175) lists `officialRecords/050D-NY-3027571_0000377.pdf` (No), `050D-NY-3027571_0000377.pdf` (Yes), `050D-NY-3027571_0000377_1A0000126_0000001.pdf` (No). The manifest gives file identifiers, not a date/title crosswalk or EFTA mapping.

**Resolution:** The 19 December correction note (`SUPPLEMENTARY/Investigations/Trump-Case-Index-and-Serial-377-Correction-2026-12-19.md`) now states one consistent position: **EFTA00158500 is a strong/probable candidate for the Serial 377 public counterpart, not a confirmed assignment.** The earlier inconsistent direction to “assign” it has been rewritten to “treat as probable candidate”; the Section 10 table now says “Probable candidate … (not confirmed)”. The July 2025 email's own wording (EFTA00151753: “Serial 377 — (same vic from the above serial) states she was not a vic of Trump”) remains an FBI summary, not a verbatim witness statement; the p.14 denial is the strongest content match but the serial mapping is still not directly printed on the EFTA00158500 pages.

---

## 5. Legal and docket update — status as of 25 December 2026

This section updates the “watch list” of the 21 December Phang/EFTA II addendum. It is a research summary of public filings, not legal advice. Court deadlines and docket entries can change; where a detail comes from a secondary docket summary rather than a PDF obtained directly, it is labelled.

### 5.1 Phang v. Blanche (D.D.C. 1:26-cv-01417-EGS; D.C. Cir. Nos. 26-5299, 26-5334, 26-5389)

- **Nov 9, 2026 — ECF 64** (3 pp.; SHA-256 `3c84b619…34ed1c2`): Judge Sullivan ordered DOJ to publish in the Epstein Library the redacted underlying FBI interview notes for FD-302 reports bearing Bates numbers **EFTA01245620, EFTA02858481 and EFTA02858491** within 14 days, with a notice of compliance within 24 hours of publication. The order is temporarily stayed if DOJ moves for a stay and expedited review in the D.C. Circuit before the 14 days expire.
- **Dec 1, 2026 — D.C. Cir. order, No. 26-5299 (Doc. #2206154; 2 pp.; SHA-256 `93ad6579…58162bc4`)**: granted the joint motion; consolidated Nos. 26-5299, 26-5334 and 26-5389; vacated the Nov. 24 deadlines in 26-5389; referred the stay-pending-appeal motion in 26-5389 to the merits panel; the Nov. 20 briefing schedule now applies in the consolidated cases.
- **Dec 10, 2026 — ECF 73** (2 pp.; SHA-256 `7a4aa64e…4d2f451`) and **ECF 73-1, Declaration of Shantrell Nicole Collier** (4 pp.; SHA-256 `6d4187d0…215d176e8`): DOJ reported that the Department still lacks an “anticipated timing for commencing publication” of foreign-language documents. The CIO declaration states: 12,382 documents imported into the subsequent review project; 8,880 attachment groups and 9,075 individual records tagged foreign language; 7,296 records viewed, including 6,251 foreign-language files; 5,724 marked responsive. Machine translation was used for initial responsiveness review; attorneys proficient in the languages are being identified to complete redaction. DOJ requested that its next status report be due **January 11, 2027**.
- **Dec 24–25 status** (per Civil Rights Litigation Clearinghouse docket summary updated Dec 22, 2026; not independently confirmed from PACER here): case ongoing in both courts; plaintiff's response to the government's motion for judgment on the pleadings due **Dec 31, 2026**; plaintiff's consolidated appellate brief due **Jan 8, 2027**; oral argument to be scheduled in **March 2027**. No appellate ruling on the notes stay was located.
- **Notes publication:** No official publication of the three note sets under ECF 64 was located in this pass; the order's own temporary-stay provision was triggered when DOJ sought a stay in the D.C. Circuit (as recited in the filings above). The three note sets are **reportedly** circulating in unauthenticated copies (five-priority addendum, 21 Dec); this pass did not obtain or authenticate them. Do not describe them as officially published by DOJ.

### 5.2 Epstein Files Transparency Act II (H.R. 185) — enacted Dec 17, 2026

- Enrolled text: H.R. 185, 119th Congress (“Epstein Files Transparency Act II”), at `govinfo.gov/content/pkg/BILLS-119hr185enr/html/BILLS-119hr185enr.htm` (20,968 bytes downloaded; SHA-256 `378d7345…afbb870861e`). It amends the Epstein Files Transparency Act, Pub. L. 119-38 (139 Stat. 656), by adding a new Section 4.
- Passage: House 415–5 and Senate 98–1 on Dec 17, 2026, overriding the presidential veto (as recited in the Drummond complaint ¶3 and contemporaneous reporting).
- Principal new mechanisms (enrolled text, new §4):
  - **§4(a):** a state AG, district attorney or other authorised state officer (on behalf of the state/residents) and a victim may sue the U.S. Attorney General in D.D.C., or in the relevant state district court, for unlawful withholding, redaction, delay, removal, concealment, failure to publish, failure to produce, or failure to justify; relief includes declaratory, injunctive, monetary, costs/fees. Courts “shall advance on the docket and expedite the disposition” (§4(a)(2)). States/residents/state or local law enforcement have a broad harm definition including investigative harm, inability to corroborate reports or obtain a victim statement, inability to obtain a victim statement, informational injury, and financial harm over $100 (§4(a)(3)).
  - **§4(b):** victim right of access to unredacted records relating to that victim, with protections for other victims; victim cause of action.
  - **§4(c)–(d):** state investigative access to records redacted from public view, including classified records in a secure facility under court-approved procedures; court filings under seal where needed; no limitation to in camera review.
  - **§4(e):** congressional access — within **7 calendar days** of a written request by any Member of Congress, the AG must provide full, unredacted access to covered records. On written notice alleging noncompliance, the AG has **30 calendar days** to remedy or provide a written justification demonstrating compliance. A Member may then sue in D.D.C. or the district covering the Member's state/district; relief includes declaratory/injunctive relief, mandamus, costs/fees.
  - **§4(f):** penalties for concealing, removing, destroying, mutilating, falsifying, withholding, misrepresenting or making a materially false statement/certification concerning required records, tied to 18 U.S.C. §§1001, 1505, 1519 and 2071 with mens rea requirements; congressional review/enforcement is a “proceeding” for §1505; compliance is within agency jurisdiction for §1519.
  - **§4(g):** definitions (“victim”, etc.).
- **DOJ posture:** Attorney General Todd Blanche has said parts of the law are unconstitutional and that DOJ will fight them in court (reported; e.g., ABC News, Dec. 18, 2026). No court ruling on EFTA II's constitutionality was located in this pass.

### 5.3 Enforcement actions and requests

| Matter | Court / forum; case no. | Filed / key dates | Primary document(s) obtained | Status / relief sought |
|---|---|---|---|---|
| **McGee v. U.S. Department of Justice et al.** — Lara Blume McGee | D.D.C. **1:26-cv-04437-EGS** (Judge Sullivan) | Complaint filed Dec 17, 2026; served Dec 21, 2026; **motion to expedite filed Dec 22, 2026 (ECF 10)** | Complaint (8 pp.; SHA-256 `93d2264c…62ae110`); ECF 10 (2 pp.; SHA-256 `71a139ea…e625b94`) | Seeks declaration that defendants violated EFTA I by refusing to disclose all Epstein Files, preliminary/permanent injunction requiring production, monetary relief, costs and fees under EFTA II §4(a)(1). ECF 10 cites §4(a)(2) and asks for a response within 30 days of service (i.e., not 60); says DOJ did not respond by the Dec 22 4:00 PM request deadline. No ruling located. |
| **Bensky, Lacerda & Berisha v. Blanche** (individual and putative class action) | S.D.N.Y. **1:26-cv-11140** | Complaint filed Dec 17, 2026; defendants served Dec 18, 2026; answer due **Feb 16, 2027** (per CourtListener docket summary) | Complaint (48 pp.; SHA-256 `06cdfa23…4f6252fc0`) | Damages and other relief for alleged failure to properly redact survivor PII, exposure/revictimisation of hundreds of women; seeks class treatment and special master to check redactions. No class certification located. |
| **State of Oklahoma ex rel. Drummond v. Blanche** | N.D. Okla. **4:26-cv-00800-SH** | Filed Dec 18, 2026 | Complaint (18 pp.; SHA-256 `29e1817c…a83226623`) | Declaratory/injunctive/mandamus relief: expedite; declare violations of EFTA §§2(a), 2(b)(2), 2(c)(1), 2(c)(2); bar common-law-privilege and “duplicative” withholding; order a withheld/redacted-record index within 14 days; order public searchable release of non-exempt records within 30 days with written justification for each remaining redaction; costs/fees. |
| **Rep. Robert Garcia request letter to AG Blanche** | House Oversight Committee (not a court filing) | Dec 17, 2026; letter asserts production due **Dec 24, 2026** | Letter (3 pp.; SHA-256 `fdc1d02a…9e007f7`) | Requests (1) all interview reports/Form FD-302s for Epstein/Maxwell/associates; (2) all charging memoranda, including drafts; (3) all documents referencing/involving Donald Trump; produced to Committee Democratic staff in searchable format. **No public DOJ response or production located as of Dec 24–25** (news reports Dec 24 note no public answer); not independently confirmed that nothing was produced non-publicly. |
| **California AG Rob Bonta letter to AG Blanche** | California Department of Justice (not a court filing) | Dec 18, 2026 | Letter (2 pp.; SHA-256 `0a1cf2d1…40147a328`) | Demands production under EFTA II §4 of all wrongfully withheld/poorly redacted materials with a California nexus; states California is authorised to investigate/prosecute trafficking and sex crimes and can sue under EFTA II if DOJ fails to comply. No California complaint located as of Dec 25. |

**Assessment.** EFTA II shifted the dispute from a single journalist-plaintiff case into a multi-front enforcement landscape: victim suits in D.D.C. and S.D.N.Y., a state-AG suit in Oklahoma, a California AG demand, and a congressional access request with a Dec 24 deadline. As of 25 December 2026 there is **no located merits ruling** on EFTA II's constitutionality, no located ruling on the McGee motion to expedite, and no located order compelling publication of the handwritten notes. The only appellate order obtained directly is the Dec 1 consolidation/stay-referral order; the only DOJ merits-status filing obtained directly is the Dec 10 report and Collier declaration.

### 5.4 Updated watch list

1. D.C. Cir. ruling on the stay-pending-appeal motion in consolidated Nos. 26-5299/26-5334/26-5389; Phang's consolidated brief (due Jan 8, 2027); D.D.C. response to DOJ's motion for judgment on the pleadings (due Dec 31, 2026); March 2027 argument.
2. Any ruling on McGee's ECF 10 motion to expedite; any later orders in 1:26-cv-04437.
3. Any DOJ response/production to Rep. Garcia or written justification under EFTA II §4(e); any Member suit.
4. Oklahoma v. Blanche (4:26-cv-00800-SH) and any California or other state action; any constitutional challenge ruling.
5. Official publication/authentication status of the 3501.045 notes (-002/-004/-006); DOJ's next foreign-language review status report (proposed Jan 11, 2027).
6. Recovery of the native case-index workbook family (four filename families above) and any 3501.045 -014/-015 production.

---

## 6. Remaining priority research leads after this pass

These remain open; none is resolved by this report.

1. **Native attachments:** IMG_8462.JPG and IMG_8430.JPG (EFTA00437376); PSI1103JEpsteinVeniceFiltn22June.pdf and PSI_1102_HBRK_StBartBalance.pdf (EFTA01166391); “TV interview video statement docx” (EFTA02005028). None is embedded in the corresponding released PDFs.
2. **Ticketmaster account/payment records:** the order shows Account #1-36251, but no payment method, payer or billing address is visible; the username/password quote indicates account access was shared. Any lawful production of account/transaction metadata would resolve payment and login questions without identifying redacted individuals by inference.
3. **Workbook family:** obtain native `Updated_Case_Index_-_50D-NY3027571_-_UNREDACTED.xlsx` (July 22), `Case_Index_-_50D_72_31E_90A_90C9A_-_UNREDACTED.xlsx` (July 30 and March chain), the March ZIP and TXT/DOCX pair; hash and compare version histories.
4. **3501.045 residual:** -002/-004/-006 notes (court-held; Phang appeal); -014/-015 (no public counterpart located; production notation 2021.10.11; the three-stream/91,381–91,385 placement remains a reported hypothesis, not independently reproduced here).
5. **EFTA01684300 banner:** compare the researcher's capture/version with the direct DOJ download (hash in §4.2).
6. **Beyoncé/Jay-Z/Combs/Victoria's Secret items 3–17** in `research/beyonce-doj-section3-trace-2026-12-21/PRIORITY_RESEARCH_QUEUE.md` remain as listed there; this pass did not advance them.
7. **Unmerged Acosta dossier branch** (`investigation/alexander-acosta-dossier-2026-12-21`, 40 commits) was read for context but not modified here; its outstanding Acosta retrievals (e.g., EFTA00190247 attachments, May 2007 Operation Leap Year materials, 2009 breach exhibits) remain on that branch's register.

---

## 7. Limitations

- OCR and PDF text layers can be wrong; dates/values printed in this report were taken from page images where visually checked (EFTA02042595, EFTA02042296, EFTA02042383 via embedded image in EFTA00437376, EFTA00317557 p.3, EFTA00095751 p.8, EFTA00158500 p.1, EFTA00161528, EFTA01648916, EFTA01684202/03 first pages, EFTA01684300 p.1, EFTA01731021 pp.23/155). Other page text is from the PDF text layer and marked as such.
- Time zones are reproduced as printed; the headers mix `+0000` timestamps and unlabelled local-style times. No conversion has been imposed.
- Redacted names and addresses were not inferred or reversed. The Ticketmaster password and account number are visible in the public record; the password value is deliberately not repeated in this report beyond what is necessary to show the record's content (the original report already refers to “the ticket password”).
- Docket facts sourced from CourtListener/Civil Rights Litigation Clearinghouse summaries are labelled; PACER itself was not queried. Court deadlines may have changed after 25 December 2026.
- No FOIA request, court filing, or contact with any person or agency was made in this pass.
- The legal-status section is a research summary, not legal advice.

---

## Appendix A — Source hashes

The full machine-readable list is in `SOURCE_HASHES.csv` (same directory). Retrieved 25 December 2026 (UTC). Key entries:

| Source | Pages | Bytes | SHA-256 |
|---|---:|---:|---|
| EFTA02042595 | 1 | 12,218 | `d05a2dbe1ad2f21440b3c7bd00621a3b122e77705aca95e3bb53e8d8b4f14817` |
| EFTA02042296 | 1 | 12,076 | `4285dabf3d037407920d2bf5a174b4d0b28b3e2be392f77267f626383a89d7ca` |
| EFTA02042383 | 2 | 161,746 | `4b3064a535c16fa499610ba0f232be4fb9d01ac009ac6668ae650a6b52e8d4b8` |
| EFTA02042431 | 2 | 171,293 | `d79e6ef7ec2c72e156df435bc050d4c7886d3e6c21222117b9944028e1fead1c` |
| EFTA02042434 | 1 | 24,353 | `e71b4426a80813c5a41e21a335fc4adc3b5e4a94605c975039f41ab3a71a5293` |
| EFTA00437376 | 2 | 82,756 | `c8e311820e6a077e2af62cd85cdb0c5312298a3461e6f15e1ac321035af27759` |
| EFTA00317557 | 3 | 113,972 | `d9c6a38f04733101a9321c333609a538675178f88b6aaaef2d409e8f97b3099b` |
| EFTA00638804 | 1 | 31,403 | `e96c0503b8e6e31b7b08e32bab11ccf307f775b43e415bc5ecb7db989dea921d` |
| EFTA02041031 | 2 | 116,965 | `52746a8a3c2a3d5b3d2889b259f0a37aeae7efa92fb98c912938f95bbc03f31f` |
| EFTA02041071 | 2 | 71,953 | `efa991ffe9372289301ffa216afbfeaefded892fb3c2102f23b24f5092a14731` |
| EFTA02040439 | 2 | 106,412 | `bf90730e55f0bd13dc10767d1c2ae3c66b0a700dbc9b4ee526b0f37b0ce6f3f5` |
| EFTA01772946 | 6 | 449,065 | `15f4af0dee159464c04796196bcf28f95db30e1398177ca7bc902703d43511ab` |
| EFTA02005028 | 1 | 44,395 | `92ef0b3fce57552e612b8c81534b29c56f45b37b8d816598cbd5b85c07fe0c43` |
| EFTA01166391 | 2 | 54,859 | `e4f644f8b508d3cf4727add8f5ceb632b7a39cb7c926b4a141c440d8088b0786` |
| EFTA00161528 | 1 | 39,466 | `b1acc21706f349c2ef33a9c49069082b8db0fe260a0a93356b518fc7f98aee26` |
| EFTA01684202 | 1 | 82,921 | `e2aa52a1b7f4c93070f841ea1f0114e373744429c5a6875514289fdf1d44fe72` |
| EFTA01684203 | 3 | 191,113 | `df1fc0ad16a60fb14fe2e8ddb27f1c1050a37fbeb15681c87ce1bf239844d74b` |
| EFTA01649038 | 1 | 22,910 | `19f4c68248e0a1faaf5a41121ae73bc56102defc5871fd2adc92da2c11f70936` |
| EFTA00164566 | 1 | 24,102 | `41d776f598871ef31b50cd3f5971eac6b3691b36198fb5a338cd6ca36061cc8c` |
| EFTA01648916 | 1 | 15,493 | `0a82221ac916423421e5fb42d4197edc5a63a99990212f9506243e0a93d27754` |
| EFTA00095751 | 63 | 3,765,148 | `31d6a49851ae9408b6d0c6ddba4d3bb6f4733fab69482ec7c1723a314b2af510` |
| EFTA01684300 | 166 | 6,159,778 | `33f461604c0703de5d7f5a740b81587f1e68e2077213b405830e3ba4bc151187` |
| EFTA00151753 | 1 | 48,564 | `201f645668edfe962c6423cc007a01b42fbb2f32c7235508c3785fad5ff594e6` |
| EFTA00158500 | 14 | 822,433 | `ba19a691bf83914dc7a922e73208c93a415ac305dd8f0d7b0c19e8d629450998` |
| EFTA00158480 | 2 | 111,497 | `76329e20bff19c00d063bfb4790787d5be699a99955fa4b2461b7629ca6faab2` |
| EFTA00091903 | 1 | 23,423 | `fed3ca47aa75a07dfbd80b463b810deb8a81df49259265fb35c072b88066a7f0` |
| EFTA01731021 | 176 | 16,628,964 | `9f2982dd3e6781f097ab4bcd379d194eaab4becdbd1f53e2986213fab16cc691` |
| EFTA01245620 | 9 | 472,493 | `2cfb18e22aa4920de1b8d65e950d2872f4f1aeea59fc071aef950ad1cec3bcc4` |
| EFTA01245629 | 1 | 212,577 | `280063aa021d86cb8abb1384920a608fd8072c387a54d4e572d72ae27dd8d9c3` |
| EFTA02858481 | 10 | 589,679 | `c9a9187e5a7df4db579919ef3ced67d3c7e4f32bddd1cdfd7d6301516796da88` |
| EFTA02858491 | 4 | 219,298 | `586e6e1399ea814963c466c1e50d3dc2549b1f43bb92ad16a6105c2dad39361f` |
| EFTA02858495 | 2 | 71,722 | `f2c4aac48f842b3c47a69468bd6c8fa011054892dc89c13cd207bd8c0ce52cb2` |
| Phang ECF 64 (Nov 9) | 3 | 97,495 | `3c84b619a431c09b6839a4a00f54bba8bbd7d50a1431b2b69bc4eb7e634ed1c2` |
| D.C. Cir. Dec 1 order (26-5299) | 2 | 49,049 | `93ad65796ffd25a66715ffde696b9720861159ecc5b836d94d17ede358162bc4` |
| Phang ECF 73 (Dec 10) | 2 | 138,405 | `7a4aa64ea1ce7fcf3c3d2670f846604b66fb3377efd8df897dadcdd814d2f451` |
| Phang ECF 73-1 Collier decl. | 4 | 255,633 | `6d4187d0a07381e7ad0d95caf4bae3d6e629db54dd47d476c053622215d176e8` |
| McGee complaint (Dec 17) | 8 | 153,146 | `93d2264c2fc6e61f7d4fb3c11054696e244535162df91cefbee56609262ae110` |
| McGee ECF 10 motion to expedite (Dec 22) | 2 | 285,499 | `71a139ea4bf547d2efb7c44a7fb41c08c11f2755e01c889071168d81de625b94` |
| Bensky complaint (Dec 17) | 48 | 282,209 | `06cdfa23be5a6578720ddfabe461f131598aaa7af7afc7b43d873c64f6252fc0` |
| Drummond complaint (Dec 18) | 18 | 450,588 | `29e1817c3c560d188c5b2d2d7291830099da971f7f5d89d8c02d955a83226623` |
| Garcia letter (Dec 17) | 3 | 198,284 | `fdc1d02af7e417215c5da01f62be8ea042507f91e8d807869a5ea37c74e007f7` |
| California AG letter (Dec 18) | 2 | 216,855 | `0a1cf2d1ea7bb40b0b5a2b06516885f5302a78d77d8643d0d6fb4ccd0147a328` |
| H.R. 185 enrolled text (govinfo) | — | 20,968 | `378d7345adc16a625a506831333a354e3d239f4e1e5b85db76414afbb870861e` |

Additional hashes downloaded for context: EFTA00190247 (DS9, 4 pp., SHA-256 `50206204…7d486ad`) and EFTA02857524 (DS12, 205 pp., SHA-256 `e42989c1…5ec25bbd`) correspond to the Acosta branch's prosecution-memo records; EFTA02042429/02042430/02042433/02042435/02042436/02042438/02042439/02042441/02042442/02042444 were downloaded as adjacent Dataset 10 records to test the ticket-thread range and were unrelated (no Beyoncé references). They are not relied on for any finding.
