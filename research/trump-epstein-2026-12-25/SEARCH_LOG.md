# Search Log — Donald Trump / Epstein-Maxwell records

**Date of searches:** 25 December 2026 (UTC)  
**Primary full-text index:** `https://epstein-data.com/api/corpus` — self-described 1,416,831 documents / 2,915,593 pages. Counts from `/count`; page text from `/document`; flight index from `/api/corpus/flights/person/...` (15,264 flights, 1991-04-25 to 2020-11-12).  
**Secondary discovery index:** `https://api.epsteingraph.com` — person page `donald-trump`; document search; used for discovery/CMS context only.  
**Scope caution:** “Trump” counts include family members, businesses, news, and political coverage; they are not relationship or wrongdoing counts. This audit reviewed core primary records through the existing Supplementary dossiers and the PDFs hashed here, and adds a targeted flight-index cross-check.

**Post-audit note (25 Dec 2026):** additional gap-review queries, the corrected flight-exhibit check and the 2005 call-detail lead are in `BIRDSEYE_GAP_REVIEW.md` and §§8–9 below; the 32 hashes in `SOURCE_HASHES.csv` were not expanded for the new records.

---

## 1. Full-text counts (epstein-data index)

| Query | Docs | Pages |
|---|---:|---:|
| `"Donald Trump"` | 3,019 | 5,127 |
| `"Trump"` | 9,065 | 18,808 |
| `"Donald J. Trump"` | 375 | 413 |
| `"Donald John Trump"` | 9 | 13 |
| `"President Trump"` | 889 | 3,257 |
| `"President Donald Trump"` | 696 | 1,276 |
| `"Trump" AND Epstein` | 3,163 | 5,098 |
| `"Donald Trump" AND Epstein` | 1,574 | 2,269 |
| `"Donald Trump" AND "Jeffrey Epstein"` | 1,075 | 1,401 |
| `"Trump" AND Maxwell` | 896 | 1,258 |
| `"Donald Trump" AND "Ghislaine Maxwell"` | 415 | 523 |
| `"Trump" AND "Mar-a-Lago"` | 382 | 491 |
| `"Trump" AND "Palm Beach"` | 996 | 1,532 |
| `"Donald Trump" AND "Melania"` | 63 | 72 |
| `"Donald Trump" AND "Ivanka"` | 61 | 75 |
| `"Donald Trump" AND "Robert Trump"` | 1 | 1 |
| `"Donald Trump" AND "Zampolli"` / `"Paolo Zampolli"` | 0 / 0 | 0 |
| `"Donald Trump" AND "Virginia Giuffre"` | 26 | 27 |
| `"Donald Trump" AND "Virginia Roberts"` | 76 | 81 |
| `"Donald Trump" AND "Maria Farmer"` | 8 | 8 |
| `"Donald Trump" AND "Stacey Williams"` | 0 | 0 |
| `"Donald Trump" AND "Jill Harth"` | 2 | 3 |
| `"Donald Trump" AND "Katie Johnson"` | 23 | 28 |
| `"Donald Trump" AND "Jane Doe"` | 238 | 295 |
| `"Donald Trump" AND "Beatrice Keul"` | 0 | 0 |
| `"Donald Trump" AND "Miss USA"` | 8 | 8 |
| `"Donald Trump" AND "Miss Teen USA"` | 2 | 2 |
| `"Donald Trump" AND "pageant"` | 23 | 23 |
| `"Donald Trump" AND "modeling"` | 49 | 59 |
| `"Donald Trump" AND "flight"` | 229 | 256 |
| `"Donald Trump" AND "flight log"` | 25 | 26 |
| `"Donald Trump" AND "Lolita Express"` | 21 | 21 |
| `"Donald Trump" AND "New Jersey"` | 118 | 129 |
| `"Donald Trump" AND "Trump Tower"` | 52 | 60 |

### Year slices for `"Donald Trump" AND <year>`

| Year | Docs / pages | Year | Docs / pages |
|---|---:|---|---:|
| 1993 | 95 / 100 | 2016 | 847 / 1,004 |
| 1994 | 112 / 117 | 2017 | not run |
| 1995 | 130 / 156 | 2018 | not run |
| 1996 | 82 / 91 | 2019 | 421 / 647 |
| 1997 | 64 / 65 | 2020 | 380 / 827 |
| 2000 | 136 / 144 | 2024 | 84 / 125 |
| 2004 | 141 / 167 | 2025 | 88 / 107 |
| 2006 | 204 / 261 | 2026 | 17 / 41 |

### Orbit / family / witness counts

| Query | Docs / pages | With Epstein |
|---|---:|---:|
| `"Melania Trump"` | 64 / 77 | 20 / 25 |
| `"Ivana Trump"` | 15 / 19 | — |
| `"Ivanka Trump"` | 146 / 191 | 43 / 45 |
| `"Donald Trump Jr."` | 57 / 69 | — |
| `"Eric Trump"` | 25 / 36 | — |
| `"Robert Trump"` | 3 / 3 | 0 / 0 |
| `"Marla Maples"` | 33 / 38 | 4 / 5 |
| `"Tiffany Trump"` | 4 / 5 | — |
| `"Jared Kushner"` | 219 / 286 | — |
| `"Paolo Zampolli"` / `"Zampolli"` | 8 / 8; 18 / 18 | — |
| `"Maria Farmer"` | 95 / 157 | — |
| `"Virginia Giuffre"` | 197 / 302 | — |
| `"Stacey Williams"` | 0 / 0 | — |
| `"Jill Harth"` | 2 / 3 | — |
| `"Katie Johnson"` | 51 / 66 | — |
| `"Beatrice Keul"` | 0 / 0 | — |

Note: Zero hits for `"Zampolli"` combined with `"Donald Trump"` reflect OCR spelling ("Zempoli") in EFTA00159321; do not use a zero co-occurrence count to erase the witness reference. Likewise Stacey Williams / Beatrice Keul allegations are in public reporting/committee materials, not yet indexed as primary EFTA documents.

---

## 2. Flight index cross-check (epstein-data, 25 Dec 2026)

| Query | Flight count | Date range | By year |
|---|---:|---|---|
| `Donald Trump` | 9 | 1993-10-11 to 1998-07-10 | 1993:2, 1994:2, 1995:1, 1997:3, 1998:1 |
| `Trump` | 11 | 1993-04-23 to 1998-07-10 | 1993:4, 1994:2, 1995:1, 1997:3, 1998:1 |
| `Donald J Trump` | 0 | — | — |
| `Melania Trump` / `Ivanka Trump` / `Robert Trump` | 0 each | — | — |
| `Ghislaine Maxwell` | 1,520 | 1991-07-26 to 2007-08-21 | — |

The 11 `"Trump"` rows include two entries naming **"Donald J. Trump"** (1993-04-23 TEB→PBI; 1993-04-26 PBI→TEB) omitted by the `Donald Trump` endpoint. Rows: 1993-04-23, 1993-04-26, 1993-10-11, 1993-10-17, 1994-05-15 (PBI→DCA), 1994-05-15 (DCA→TEB), 1995-08-13, 1997-01-05, 1997-07-19, 1997-12-06, 1998-07-10. Three flights (all 1997–1998) carry a flight-level `primary` tag, but only **1997-01-05** has a `primary` passenger attestation naming Trump; on 1997-12-06 and 1998-07-10 the primary attestation lists other passengers without Trump, so Trump appears only via `epsteinexposed`. The 1993–1995 rows rely on `dleerdefi` / `epsteinexposed` transcriptions in the JSON. Maxwell is listed on 3 of the 7 1993–1995 rows; there is no 1996 row. This API view does **not** reconcile EFTA00028716's "at least eight flights 1993-1996, at least four with Maxwell."

**Post-audit correction (25 Dec 2026):** direct page-image review of DOJ Government Exhibit 662-RR (118 pp., `https://www.justice.gov/ag/media/1391276/dl`; transcription `EFTA02846460`) shows Trump named in **eight entries** — 23 & 25 Apr 1993, 11 & 17 Oct 1993, 15 May 1994 (two legs), 13 Aug 1995, and 5 Jan 1997 — i.e. seven 1993–95 legs plus one Jan 1997 leg. The 1997-07-19, 1997-12-06 and 1998-07-10 API rows are not supported by the primary pages (pp. 51 and 57; and no match found for 19 Jul 1997) and rely on `epsteinexposed` only. The primary exhibit therefore supports the travel pattern more strongly than the API tags, while the AUSA's 1993–96/4-Maxwell count remains unreconciled; see §9.

Saved raw responses: `trump-research/flights_Donald_Trump.json`, `trump-research/flights_Trump.json`.

---

## 3. Epstein Graph cross-check (discovery only)

- Person `donald-trump`: **4,206 documents / 41,009 mentions / 2,544 emails / 4 flight-log documents / 8,584 co-mention connections**. Document types: 2,544 email, 551 news clipping, 209 financial record, 158 legal filing, 150 correspondence, 126 other, 103 memo, 99 FBI report, 66 deposition, 46 phone record, 45 photograph, 30 interview notes, 27 letter, 18 witness statement, 17 audio, 5 court order, 4 flight log, 2 police report, 2 subpoena, 2 video, 1 search warrant, 1 property record.
- Data sources: epstein_transparency_act 2,248; oversight_11122025 1,784; oversight_09082025 111; cv-07433 29; cv-10904 8; cr-00330 5; CASE18-2868 5; cv-80736 4; 50-2019-CA-014681 3; cv-80119 2; mc-00025 2; cv-00484 2; cr-00490 2; hjc_judiciary_2026 1.
- Top co-mention “connections”: Jeffrey Epstein 2,925; Ghislaine Maxwell 528; Bill Clinton 501; Steve Bannon 328; Alan Dershowitz 301; Michael Wolff 287; Prince Andrew 261; Richard Kahn 183; Leslie Wexner 175; Bradley J. Edwards 173; Hillary Clinton 161; Landon Thomas Jr. 137; Jane Doe 137; Larry Visoski 134; E:Jeeitunes@Gmail.Com 119; David Copperfield 116; Kathy Ruemmler 107; Jack Alan Goldberger 105; Scott Rothstein 97; Woody Allen 94. These are **document co-mentions mixing news, politics, filings, emails and duplicates**, not a relationship map.
- EG search `Donald Trump`: total **5,242** results (first page 50 returned): 3,143 email, 676 news clipping, 239 correspondence, 237 legal filing, 217 financial record, 177 other, 116 memo, 115 FBI report, 80 deposition, 56 phone record, 49 photograph, 36 interview notes, 34 letter, 29 witness statement, 15 audio, 7 court order, 4 flight log, 3 property record, 2 police report, 2 subpoena, 1 search warrant. Top source counts include epstein_transparency_act 3,067, oversight_11122025 1,937, oversight_09082025 112, cv-07433 48, cv-10904 17, cr-00330 12.

---

## 4. Black Book raw-text check (new)

- `BLACKBOOK` raw text (`epsteingraph` `/api/documents/BLACKBOOK`; same as `CASE18286811` copy) contains 3 "Trump" hits: **"Trump Blaine & Robert"**, **"Trump, Ivana"**, **"Trump, Ivanka"**.
- No "Donald Trump", "Donal", or "Donld" Trump entry appears in the raw text (OCR-limited; "Dona" hits were other surnames).
- Register: Donald Trump row 330 (`Reg.`); Ivanka row 331 (`Reg.`); Melania row 332 (`Reg.`); Robert row 333 (`Black book`). Epstein Graph's `black_book: 1` data-source hit for "Donald Trump" is the BLACKBOOK document containing family entries.

---

## 5. How results were reviewed

1. Counted key terms/years/orbit names on epstein-data; saved raw counts and flight-index JSON.
2. Read the existing ten `SUPPLEMENTARY/Investigations/Trump-*` dossiers to establish the existing primary-record baseline and avoid duplicating or contradicting corrected findings.
3. Fetched Epstein Graph raw text for 31 selected primary documents; verified key quotes/headers for EFTA00028716, EFTA00654425, EFTA01028620, the 2010 deposition, Reiter FD-302, EFTA00159321, EFTA01245656, EFTA01248567, EFTA00090339, EFTA00158500, EFTA00158676, EFTA01683870, EFTA01245620/2858481/2858491/2858495, EFTA00164939, EFTA00164897, EFTA01648955, EFTA00029389, and the flight-custody documents.
4. Downloaded/hashed 32 official/primary PDFs (`SOURCE_HASHES.csv`: 31 DOJ + 1 Epstein-data mirror for EFTA02841117).
5. Cross-checked the merged epstein-data flight index against the prosecutor email and primary logbook checks; recorded the unresolved count/Maxwell discrepancy.
6. Kept sensitive witness/allegation details out of this folder; preserved victim anonymity.

---

## 6. Reproducible query examples

```bash
# Counts
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Donald%20Trump%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Donald%20Trump%22%20AND%20Epstein'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Donald%20Trump%22%20AND%20%22Ghislaine%20Maxwell%22'

# Flight index (endpoint shows 9 for "Donald Trump"; "Trump" includes two "Donald J. Trump" rows: 11)
curl -s 'https://epstein-data.com/api/corpus/flights/person/Donald%20Trump'
curl -s 'https://epstein-data.com/api/corpus/flights/person/Trump'

# Representative page text
curl -s 'https://epstein-data.com/api/corpus/document/EFTA00028716/0'
curl -s 'https://epstein-data.com/api/corpus/document/EFTA00654425/0'
curl -s 'https://epstein-data.com/api/corpus/document/EFTA01028620/0'

# Epstein Graph
curl -s 'https://api.epsteingraph.com/api/people/donald-trump?limit=50&offset=0'
curl -s 'https://api.epsteingraph.com/api/documents/BLACKBOOK'
```

DOJ PDFs were downloaded with the public age-verification cookie (`justiceGovAgeVerified=true`) from `https://www.justice.gov/epstein/files/DataSet%20{8..13}/{EFTA}.pdf`. EFTA02841117 (trial transcript) was not at DataSet 8–13; hashed from `https://epstein-data.com/pdf/EFTA02841117.pdf` and flagged `mirror`.

---

## 7. Caveats

- Counts are dynamic and include news, duplicates, political commentary and all family members; “Trump” count (9,065) is not a Trump–Epstein relationship count.
- Epstein Graph counts/aliases have false merges and include non-primary items; do not use “connections” as a social graph.
- 3,019 `"Donald Trump"` docs were not individually reviewed in this pass; core primary corpus was reviewed via existing Supplementary dossiers and selected PDFs.
- The merged flight index is derivative and its `primary` tags are incomplete. The API tags only 1 row (1997-01-05) as a `primary` attestation naming Trump, but the primary trial exhibit names him in eight entries (7 in 1993–95; 5 Jan 1997); three later 1997–98 API rows are unsupported by the primary exhibit. Do not treat 11 as a final flight count, and do not treat the API tags as the full primary record.
- Victim/witness details intentionally omitted; refer to Supplementary dossiers and court records with privacy protections.
- 2026 staff reports are partisan and not judicial findings; 2025–26 DOJ/FBI handling records are not evidence of prior knowledge.

---

## 8. Post-audit gap-review queries (25 Dec 2026)

The `/search` endpoint returns a ranked sample rather than an exhaustive list; the `/count` endpoint supplies document/page totals. Additional targeted counts (docs / pages) used in `BIRDSEYE_GAP_REVIEW.md`:

| Query | Docs / pages | Relevance |
|---|---:|---|
| `"Donald Trump" AND "Trump Foundation"` | 3 / 3 | No Epstein–Trump Foundation donation record surfaced; hits were unrelated news/Wikipedia copies. |
| `"Donald Trump" AND "Trump University"` | 13 / 16 | Mostly unrelated news/Wikipedia copies. |
| `"Donald Trump" AND "Miss Universe"` | 19 / 19 | Pageant/media mentions; no abuse link. |
| `"Donald Trump" AND donation` / `donations` | 37 / 45; 82 / 90 | Broad political/news noise; not a Trump–Epstein payment count. |
| `"Donald Trump" AND "Mar-a-Lago" AND "club"` | 107 / 134 | Mixed venue/news/records. |
| `"Donald Trump" AND casino` / `"Trump Taj Mahal"` | 24 / 25; 7 / 7 | Includes the 2012 Epstein–Weingarten email (`HOUSE_OVERSIGHT_029679`). |
| `Houraney` | 4 / 6 | 2019 NYT calendar-girl reporting and Jill Harth material. |
| `"calendar girl" AND Trump` | 2 / 3 | 2019 NYT/WaPo clones. |
| `"Anna Malova"` | 1 / 1 | Email recipient line only; Reuters/Guardian reporting not in corpus. |
| `"Karin Models" AND Epstein` | 125 / 133 | Agency traffic; shows model-industry route, not abuse by every entrant. |
| `Seynhaeve` / `"Laura Belle"` | 3 / 3; 15 / 24 | 1997 photo captions in House Oversight estate book; `Laura Belle` mostly false positives. |
| `"Paolo Zampolli"` / `Zampolli` | 8 / 8; 18 / 18 | Modeling agent mentions; `Zempoli` is the FD-302 spelling. |
| `"Melania" AND "Maxwell"` | 20 / 22 | Includes 2002 email (`EFTA02332411`) copies, 2000 photo captions and news. |
| `"Melania" AND "jeevacation"` | 35 / 35 | Mostly 2016–2019 news/commentary. |
| `"never got a massage"` | 12 / 16 | Mostly Dershowitz material; target Epstein–Wolff email is `HOUSE_OVERSIGHT_023044` / `EFTA01028632`. |
| `"came to my house many times"` | 4 / 4 | Copies of the 1 Feb 2019 Epstein–Wolff email. |
| `"able to take him down"` | 5 / 5 | Copies of the 3 Dec 2018 iMessage. |

The 2002 quote, 1993/1999 photo-video reports, 1996 pageant Reuters report and 2026 Melania statement were checked through public web sources rather than `/count`; citations are in `BIRDSEYE_GAP_REVIEW.md` and the primary/archival originals still need retrieval.

---

## 9. Post-audit verification: primary exhibit pages and call-detail record (25 Dec 2026)

**Primary flight exhibit.** Downloaded DOJ Government Exhibit 662-RR (`https://www.justice.gov/ag/media/1391276/dl`, 118 pp., title "B. Flight Log_Released in U.S. v. Maxwell") and compared page images with the Carstensen transcription (`EFTA02846460`). Pages 18, 24, 27, 37 and 45 show Donald Trump named in eight entries: 23 & 25 Apr 1993 (pp. 18; flights 310/311), 11 & 17 Oct 1993 (p.24; flight 413 on 17 Oct; 11 Oct flight no. partly legible), 15 May 1994 (p.27; flights 516/517), 13 Aug 1995 (p.37; flight 741), and 5 Jan 1997 (p.45; flight 934). Pages 51 (6 Dec 1997, flight 1053) and 57 (10 Jul 1998, flight 1128) do **not** list Trump; the corresponding epstein-data rows rely solely on `epsteinexposed`. Discrepancies noted: primary page 18 says 25 Apr 1993 (index says 26 Apr); primary p.24 appears to show TCB rather than TEB for 11/17 Oct 1993; p.45 header year is messy (row reads Jan 5). These are leads for high-resolution image verification.

**Call-detail record.** `EFTA01263776` ("Voice Usage For: (917)855-3363", 255 pp.; duplicate extract `EFTA01263892`) is the AT&T CDR for Sarah Kellen's cell. Page 116 item 6284 reads `02/06/05 17:55:14, 5618332466 → 9178553363, 0:22` (UTC per the header). `561 833 2466` is the `(h)` number in the Donald Trump / The Trump Organization / Mar-a-Lago Club entry in the black-book copy `HOUSE_OVERSIGHT_000294` (*Giuffre v. Maxwell* Doc. 36-12 p.37; duplicates `HOUSE_OVERSIGHT_014211`, `EFTA02779392`); `917-855-3363` is confirmed as Sarah Kellen's cell by Cingular invoices (`EFTA00203945`, etc.) and testimony (`DOJ-OGR-00011773`). Corpus `/count` exact-digit queries: `5618332466` = 1 doc / 1 page (the CDR page only); `9178553363` = 133 docs / 494 pages (CDR and phone records). **Limit:** one 22-second call between numbers; caller/answerer and any conversation with Trump or Epstein are not established.

**Other follow-up checks.** Re-fetched the 2002 New York magazine profile (`https://nymag.com/nymetro/news/people/n_7912/`) and confirmed its single Trump quote paragraph. Retrieved the Reuters investigation via Economic Times reprint (20 Nov 2026) and confirmed the Houraney/1996 American Dream Calendar pageant passage, plus the 1998 Brunel/Karin and Feb 1999 flight context; those remain attributed reporting, not official pageant/flight records.

---

## 10. External document-repository search — Scribd, DocumentCloud, PlainSite and related sites (25 Dec 2026)

Full search notes and access limits are in `EXTERNAL_REPOSITORY_SEARCH.md`. Key queries and corpus follow-ups:

- **Scribd / web document search:** `site:scribd.com "Donald Trump" "Jeffrey Epstein"`; `site:scribd.com "Jeffrey Epstein" "Donald Trump" flight logs`; `site:scribd.com "1997 Jill Harth Lawsuit"`; `site:scribd.com "Jill Harth" "Donald Trump" complaint`; `site:scribd.com "Michele Dargan" Trump Epstein`; `site:scribd.com "Mar-a-Lago" "banned" Epstein members list Trump`; `site:documentcloud.org "Epstein" "Trump" complaint OR deposition OR affidavit OR FBI`; `site:archive.org "Jeffrey Epstein" "Donald Trump" flight logs OR deposition OR "Harth"`.
- **Results triage:** the Harth complaint (13 pp. Scribd preview, Law&Crime), a *Doe v. Trump* dismissal notice, flight-log compilations (derivative), and `UNSEALED Epstein Docs - 2000 Pages` (known 2019 unsealed materials) were found. DocumentCloud showed `New Epstein files related to Trump` (the March 2026 16-page release already covered in the repo's DS12/Phang files), a Trump libel complaint over the WSJ birthday-letter article, a *Doe v. Trump* complaint, and an American Oversight records complaint. DocumentCloud/S3 returned Cloudflare 403 to automated retrieval; no bypass attempted.
- **Additional corpus queries that located missing records:** `"speakerphone" AND "DONALD TRUMP"` = 29 docs/30 pages; `"actively recruiting girls"` = 1/1 (`EFTA01245431`); `"JEFFREY EPSTEIN and DONALD TRUMP together"` = 1/1 (`EFTA01245431`); `"Michele Dargan"` = 153/454; `"Epstein is not a member"` = 7/32; `"not a member" AND "Maralago"` = 7/32; `"only person who picked up the phone"` = 1 doc/2 pages (`EFTA00043963` pp.168, 201).
- **New records:** 29 Jul 2009 Dargan–Edwards email (Trump: Epstein is not a member; would not confirm/deny past membership; would not comment on ban or recruitment from Mar-a-Lago); `EFTA02857857` / `EFTA01246244` (2020 FD-302 speakerphone call with Trump during massage); `EFTA01245431` (2021 FD-302 secondhand claims, low reliability); Bradley Edwards 2018 favorable statement (news-roundup copy). Full Harth complaint and 2009 Palm Beach Daily News article/2018 Edwards interview remain retrieval targets.
- **Excluded:** unredacted address-book uploads, viral compilations (`Trump Finance and Underage Sex Party`, `Trump Epstein 1`, “pedogate” files), and Reddit-compiled flight spreadsheets as non-primary. No unredacted private contact data copied; no paywall bypassed.

---

## 11. Follow-up: 14 October 2009 Goldberger–Garten email and unredacted-version dispute (25 Dec 2026)

This follow-up began while locating the Dargan and Edwards leads and ran through corpus, congressional and reporting sources; it is not an external-repository download.

**Corpus queries** via `/api/corpus/count` (25 Dec 2026):

| Query | Docs / pages | Result |
|---|---:|---|
| `"Alan Garten" AND Trump` | 55 / 57 | Includes `EFTA00740636` (visible redacted email) and Garten contact/case references. |
| `"never asked to leave"` | 0 / 0 | No hit in public corpus text; consistent with the body redaction in `EFTA00740636`. |
| `"may have been a guest"` | 0 / 0 | No hit in public corpus text. |
| `"Burt Lemke"` | 0 / 0 | No hit in public corpus text. |
| `"Lemke" AND "Epstein" AND "Trump"` | 0 / 0 | No hit in public corpus text. |
| `"20 minute phone conference"` | 1 / 1 | `EFTA00740636` p.1 only. |
| `"Garten arranged"` | 1 / 1 | `EFTA00740636` p.1 only. |

**Document checks:** `EFTA00740636` (2 pp.) and `EFTA00740637` (1 p.) were read through the epstein-data document API. Page 1 of `EFTA00740636` shows Epstein forwarding Jack Goldberger's 14 Oct 2009 2:16 PM email (subject “Trump”) to Gmax; the visible text names Alan Garten, a 20-minute phone conference with Trump and “Brad” in lieu of a deposition, and then redacts the remainder. The remaining page and `EFTA00740637` carry the firm confidentiality footer.

**Web/congressional checks:**
- Web searches included `"Michele Dargan" Epstein Trump 2009 Palm Beach Daily News`; `"Epstein" "not a member" "Mar-a-Lago" Trump 2009 Dargan`; `"Spoke to Alan Garten" "never asked to leave" Trump Epstein email`; `site:documentcloud.org "Goldberger" "Garten" Trump Epstein 2009 email`; `"Goldman" "unredacted" Epstein email "March 18" 2026 "never asked to leave"`; and a search for the House Judiciary Democrats' 2026 staff report.
- **ABC News** (10–11 Feb 2026) reported Rep. Raskin's account of the unredacted email; ABC said it had not seen the document; a Justice Department official said the redacted portion was a privileged communication between Epstein and his lawyer. **People** (9 Feb 2026) reported Raskin's remarks after reviewing unredacted documents on 9 Feb 2026. **Axios** (10 Feb 2026), cited in HJC footnote 120, returned Cloudflare 403 to automated access and was not independently fetched.
- **New Republic** (18 Mar 2026) reported Rep. Goldman displayed a blown-up poster of the email on the House floor. The **Congressional Record** for 18 Mar 2026 (H2557; GovInfo PDF `CREC-2026-03-18-pt1-PgH2557-2.pdf`, 2 pp., 232,317 bytes, SHA-256 `35b5f29092db986b705316f587e66d23106b5d97dcd6dc423e64bfda6b23526b`) records Goldman's remarks and quotes the email's “I may have been there with my wife” passage, but does not transcribe the full poster.
- **House Judiciary Committee Democrats staff report**, released 26 Oct 2026: downloaded official PDF (1,468,109 bytes; SHA-256 `9df6a14af1c73ee4c52adae883c9510d823c4dae842e6177a0ddb617e6828435`); pp. 38–40 discuss the email and reproduce a recreation on p. 40. HJC staff argue the DOJ redaction is unlawful and call the “kicked out” account false; those are staff positions, not court findings. No court ruling on the redaction/privilege dispute was located.
- **The Independent** (31 Dec 2025) summarized WSJ reporting that former Mar-a-Lago staff said Epstein was not a fee-paying member but received house calls, and that a 2003 complaint by a then-18-year-old worker led a manager to fax Trump, who agreed to sever ties; the WSJ original and underlying records/interview notes were not independently reviewed.

**Output:** new `2009-EMAIL-AND-MARALAGO-BAN.md`; updated `REPORT.md` (§2.8, §3.4, §6, §7), `EVIDENCE_INDEX.md` (§1.5, §3, §5), `NETWORK_MAP.md`, `PRIORITY_RESEARCH_QUEUE.md`, `EXTERNAL_REPOSITORY_SEARCH.md` and `BIRDSEYE_GAP_REVIEW.md`. `EFTA00740636`/`EFTA00740637` are not yet hashed in `SOURCE_HASHES.csv`; no victim/witness identities added and no redactions reversed.

---

## 12. Follow-up 2: more unredacted readings, manager-name discrepancy, Mar-a-Lago membership conflict, and 2018 Edwards video (25 Dec 2026)

This pass followed the 14 Oct 2009 email lead through public congressional readings and reporting; it did not bypass any paywall or login gate.

**Corpus counts** via `/api/corpus/count` (25 Dec 2026):

| Query | Docs / pages | Result |
|---|---:|---|
| `"Burt Lemke"` | 0 / 0 | No hit in public corpus text. |
| `"Bernd Lembcke"` | 0 / 0 | No hit in public corpus text. |
| `"Lembcke"` | 1 / 1 | False positive: a medical-journal reference (`EFTA00566738` p.18). |
| `"Bernd" AND "Epstein"` | 4 / 4 | Newsletters/unrelated; no manager hit. |
| `"Michele Dargan" AND "Trump"` | 18 / 39 | Dargan–Edwards thread copies and a few other files. |
| `"Epstein is not a member"` | 7 / 32 | Dargan email copies only. |
| `"would not confirm or deny"` | 7 / 32 | Same cluster. |
| `"Account closed 10/07"` | 0 / 0 | No hit in public corpus text. |
| `"Grifter's Club"` | 0 / 0 | No hit in public corpus text. |
| `"Mar-a-Lago" AND "membership"` | 13 / 13 | Includes *Giuffre v. Maxwell* discovery request/response docs cited below. |
| `"dues-paying" AND Epstein` | 1 / 1 | Unrelated news clip (`EFTA00045963` p.287). |

**Document checks through epstein-data API:**
- `EFTA01099665` pp.20, 22, 28–31, 153–163: the 29 July 2009 Dargan–Edwards thread. Page 20/158–159 contains Edwards's 30 July 2009 2:36 PM reply (“Thank you. We have our answer then … a no comment from Trump. He's banned. Don't worry, we will get the official word”); pp.22/161 contain a 30 July 6:06 PM note about a hearing; pp.30/155 contain Dargan's 31 July 11:20 AM reply. Edwards's “He's banned” is his characterization/inference from Trump's no comment, not a statement by Trump.
- `EFTA00261288` (34 pages, 2009 Dargan news-clipping collection) was downloaded to text and searched for `not a member`, `would not confirm`, `banned`, `July 29–31, 2009`; it contains the July 15, 2009 Dargan article and other 2009 clips, but no article carrying the Trump “not a member” exchange. No 2009 *Palm Beach Daily News* article on the exchange located in this pass.
- `EFTA02779148` p.3 (Doc. 35-1 filed 26 Feb 2016, p.4 of 4), `EFTA02779189` p.14 and `EFTA00605860` p.10: *Giuffre v. Maxwell* Document Request No. 35 asked for “[a]ll documents reflecting you or Jeffrey Epstein's membership or visits to the Mar-a-Lago Club … between the years 1999 and 2002”; response: “Ms. Maxwell has been unable to locate any documents responsive to this Request.” Non-production, not proof of nonexistence.

**C-SPAN and Congressional Record:**
- C-SPAN program 673155, *Rep. Jamie Raskin News Conference on Epstein Files*, event date 9 Feb 2026, 17:09, video/transcript page `https://www.c-span.org/program/news-conference/rep-jamie-raskin-news-conference-on-epstein-files/673155` returned HTTP 200. Transcript retrieved via C-SPAN's public `common/services/transcript/` endpoint with `videoId=673155&videoType=program&transcriptType=cc` (local JSON 35,965 chars, SHA-256 `8345eb419ab65d110f98131d9a7cd9600db0c4aabafbe28e3d2d0cdda4c9165d`). Key timestamps: ~3:40–5:26 (Raskin describes Epstein-to-Maxwell forwarded lawyer email; “Epstein's lawyers quoted Trump as saying … not a member of Mar-a-Lago but a guest … never been asked to leave”) and ~10:12–10:58 (“Donald Trump then allegedly said …”). Closed-caption errors noted (“ECKSTEIN,” “AGHAST,” “WEXLER”); verify against video.
- Cong. Rec. 5 Mar 2026, H2431 (“HIGHLIGHTING EPSTEIN FILES,” Rep. Frost): GovInfo HTML `CREC-2026-03-05-pt1-PgH2431-4.htm` (1,886 bytes; SHA-256 `5e5a1ef2ff067fd5b14ad1502890120800ae76d69a20f8327c02a1bd64314f8b`) and PDF `CREC-2026-03-05-pt1-PgH2431-4.pdf` (1 page, 226,738 bytes; SHA-256 `b5e2e5d4ebc7f7d8bf9ed3f17a7c56fe3a07ad2a69fafe9ba8c1dbf5ba7e8fc1`). The reading identifies manager **Bernd Lembcke**.
- HJC report pp. 38–40 rendered as page images (150 dpi) and inspected: the body text and recreation visibly print “Burt Lemke,” not “Bernd Lembcke.” The discrepancy between the 5 March Congressional Record and the 26 October HJC report is recorded; the original unredacted email was not available for inspection.
- MS NOW, Victor Brand, 4 June 2026, “Todd Blanche’s defense of Epstein files redaction raises questions” (HTTP 200): reports Rep. Madeleine Dean held up handwritten notes at a hearing and read from them; Blanche said DOJ was “legally obligated” to redact because it was “a privileged communication between counsel.” Used as secondary reporting; her notes are not a verbatim exhibit.

**Mar-a-Lago membership/ban reporting:**
- Web searches included `"Burt Lemke"`; `"Bert Lemke" OR "Burt Lemke" "Mar-a-Lago" manager Trump`; `"Bernd Lembcke" Epstein`; `"Grifter's Club" Epstein Mar-a-Lago member until 2007 membership documents Miami Herald`; `"Miami Herald" "Trump said Epstein was never a member of Mar-a-Lago. He was" 2020`; and WSJ phrase searches.
- Miami Herald article (Kevin G. Hall, 4 Aug 2020; updated 21 Jan 2021) and CNBC (Dan Mangan, 4 Aug 2020) and PolitiFact (31 July 2025) report on *The Grifter's Club*: authors viewed a registry spreadsheet showing Epstein's account “Account closed 10/07” / closed October 2007; book says he was a member until then and banned after an incident with a member's teenage daughter; Trump Organization denied dues-paying membership. The book was not directly inspected; underlying registry is not public.
- WSJ, Rebecca Ballhaus & Khadeeja Safdar, 30 Dec 2025, “Exclusive: The Incident That Prompted Trump to Ban Epstein From Mar-a-Lago’s Spa” (`https://www.wsj.com/us-news/trump-epstein-mar-a-lago-ban-2011dc53`): direct automated GET returned HTTP 401; public WSJ post/search snippets and summaries in *The Independent* (31 Dec 2025), Forbes (31 Dec 2025) and Mediaite (31 Dec 2025) were reviewed. WSJ snippets report former staff saying Epstein was not a dues-paying member, received spa house calls, was treated like one, and that a 2003 complaint by a then-18-year-old spa worker led to a manager's fax to Trump and a ban from spa services; no police report. No paywall bypass; original not fully read; underlying fax/complaint not obtained.
- USA Today/Palm Beach Daily News (30 May 2025) retirement report for Bernd Lembcke (HTTP 402 on direct automated GET; search-index summary reviewed) states he was Mar-a-Lago's executive vice president/managing director for 30 years. Used only for identity context.

**2018 Bradley Edwards interview:**
- Original article: *The Conscious Resistance Network*, Derrick Broze, 5 Dec 2018, “Attorney Bradley Edwards Explains the Latest on Jeffrey Epstein’s Prosecution” (`https://theconsciousresistance.com/attorney-bradley-edwards-epstein/`, HTTP 200; meta `article:published_time` 2018-12-05). It embeds a PeerTube/VoluntaryTube video (`https://voluntarytube.com/videos/embed/539c1db0-c306-48ee-a70a-6e6eab806ef8`).
- VoluntaryTube API (`https://voluntarytube.com/api/v1/videos/539c1db0-c306-48ee-a70a-6e6eab806ef8`): duration 503 seconds (8:23), published 2023-12-27, 720p MP4 listed; captions endpoint returned no caption files. The video itself was not transcribed or downloaded in this pass.
- Daily Caller (2 Jan 2024) and Newsweek (3 Jan 2024) articles were fetched and quote additional lines: Edwards said Trump “was very helpful in the information that he gave and gave no indication whatsoever that he was involved in anything untoward whatsoever,” and had “good information, that checked out … we didn’t have to take a deposition of him.” Those quotations remain secondary until the video is reviewed.

**Output:** updated `2009-EMAIL-AND-MARALAGO-BAN.md` (expanded to cover unredacted readings, manager-name discrepancy and membership/ban conflict), `REPORT.md`, `EVIDENCE_INDEX.md`, `NETWORK_MAP.md`, `PRIORITY_RESEARCH_QUEUE.md`, `EXTERNAL_REPOSITORY_SEARCH.md` and `BIRDSEYE_GAP_REVIEW.md`. New unhashed IDs: `EFTA02779148`, `EFTA02779189`, `EFTA00605860`; first-time inspected IDs include `EFTA00261288`. No victim/witness identities added; no redactions reversed; no private individuals contacted.

---

## 13. Follow-up 3: 2 June hearing transcript, Oversight GOP report, Goldman floor video, and 2018 Edwards transcript (25 Dec 2026)

**2 June 2026 House Appropriations subcommittee hearing.**
- C-SPAN event **443671** / program **680304**, *Acting Attorney General Blanche Testifies at Justice Department Oversight Hearing*, event date 2 June 2026, length **1:52:26**: `https://www.c-span.org/event/house-committee/acting-attorney-general-blanche-testifies-on-oversight-of-justice-dept/443671` and `https://www.c-span.org/program/house-committee/acting-attorney-general-blanche-testifies-at-justice-department-oversight-hearing/680304`.
- Closed-caption transcript fetched via `/common/services/transcript/?videoId=680304&videoType=program&transcriptType=cc`: 180,717 bytes; SHA-256 `226ca4ea50fe4e9ca9e35e808da880f52c5558ef376c7ed2ebf6cc7eb1d6c86d`. Parts 128–130 (offsets 01:48:40, 01:49:59, 01:51:38) record Rep. Madeleine Dean reading from handwritten notes (“JE never expelled from Mar-a-Lago. No, he was not a member. Never asked to leave…”; “Brad has also talked to the manager of Mar-a-Lago. He confirmed JE never asked to leave Mar-a-Lago”) and Blanche beginning “The Epstein Transparency Act requires us to redact victims. We also have other laws…”. The C-SPAN caption transcript **omits names** (Goldberger, Garten, Lemke/Lembcke) and cuts off Blanche's privilege sentence before jumping to the adjournment.
- C-SPAN user clip 5201188 (uploaded 3 June 2026) transcript service returned an empty parts list (`{"parts":[]}`); not usable for transcript text.
- HillCalls transcript page `https://hillcalls.com/hearings/2026-06-02-house-appropriations-119286` (local HTML 237,041 bytes; SHA-256 `07644a07573d755f903f05516d01e3799884dedff497bb44c135a0b125062d66`) is marked speech-recognition; it renders the names as “Jack Goldberger,” “Alan Garten” and **“Bert Lemke”** and records Blanche's reply that “the reason why that was redacted is because that's, um, a privileged communication between counsel” and that it was redacted “for another purpose, which we're legally um obligated to do.” MS NOW (Victor Brand, 4 June 2026, fetched HTTP 200) confirms the “privileged communication between counsel” quote and the handwritten-notepad description. None of the C-SPAN caption/HillCalls text is an official verbatim transcript; check video before quoting.
- Manager-name variants now documented: Frost/H2431 = **Bernd Lembcke**; HJC report = **Burt Lemke**; HillCalls auto-transcript of Dean = **Bert Lemke**; C-SPAN captions = omitted. Public records identify Bernd Lembcke as longtime Mar-a-Lago EVP/managing director. Original unredacted email remains unproduced; exact original spelling unresolved.

**House Oversight Republican majority staff report.**
- Official PDF: `https://oversight.house.gov/wp-content/uploads/2026/11/A-Review-of-the-Federal-Governments-Mishandling-of-the-Jeffrey-Epstein-and-Ghislaine-Maxwell-Criminal-Investigations_OGR-Maj-Report.pdf`, released 10 Nov 2026, 137 pages, 1,805,967 bytes, SHA-256 `549f38337f556f309c695b9608e820eff121fa7b0149a2189bb4523eab76b5bc`; text extracted with `pdftotext -layout`.
- Full-text search found **no** mention of the 14 Oct 2009 Goldberger email: no hits for “Garten,” “Lembcke,” “Lemke,” “Burt Lemke,” “Bernd,” “October 14, 2009,” “October 2009,” “2009 email,” “never asked to leave” or “privileged communication.” “Goldberger” appears only in unrelated Reinhart/office-sharing passages (pp. 50 and context); “Raskin” appears in a Plaskett-phone-call passage, not about the email. Section V.C (pp. 125–129) asserts Democrats focused on Trump and says witness testimony/records did not implicate him; footnote 759 cites the WSJ spa-ban article (cited as Dec. 31, 2025) for the statement that Trump reportedly banned Epstein after learning of a spa employee complaint. Treated as partisan staff report; no finding.

**Goldman floor presentation video.**
- New Republic's 18 Mar 2026 article includes a third-party screenshot (`https://images.newrepublic.com/31a9f1dee33826211e31c8a8f4934c29a9344bbe.png?w=922`, saved local 70,450 bytes; SHA-256 `5ceba767352fb17a1a783ca5a994056e26a4f74aa106f67cdc07d44532a42845`) embedding an X post by @smalls2672. The screenshot's left panel is a low-resolution typed bullet transcription; not usable as primary text.
- The linked floor video (Forbes Breaking News, YouTube `https://youtu.be/OLnU9IWEIgw`, uploaded 18 Mar 2026, 385 s, 1280×720) was downloaded with `yt-dlp` (local MP4 SHA-256 `c8e4a0d80c4ccced0ce30ef70cf4fd1d1c2a50deb5d4202434ed16b8f3d4e49b`). Extracted frames around 5:25–5:35 show Goldman successively displaying (a) the public **redacted** `EFTA00740636` page and (b) a typed transcription sheet headed “BELOW WAS REDACTED,” not a photograph of the unredacted original. Reports calling it a poster of the email are imprecise; the visible unredacted portion was a typed summary/reconstruction. The manager-name line on the poster is not reliably legible at 720p.

**Public mirrored redacted PDF.** `https://media-cdn.rollcall.com/epstein-files/EFTA00740636.pdf` returned a 2-page 77,578-byte PDF, SHA-256 `ff316f46de6a5032fb3feb84bdf9c7f8390bc7d09a7b2edd079da861e414d87c`; public redacted copy only (mirror, not added to `SOURCE_HASHES.csv`).

**Bradley Edwards 2018 interview — audio and machine transcript.**
- Source: Conscious Resistance article 5 Dec 2018 (`https://theconsciousresistance.com/attorney-bradley-edwards-epstein/`); VoluntaryTube/PeerTube UUID `539c1db0-c306-48ee-a70a-6e6eab806ef8`; API metadata duration 503 s, 720p/480p MP4, `publishedAt` 2023-12-27, captions `{"total":0,"data":[]}`.
- 480p video (`...-480.mp4`) fetched and audio extracted with ffmpeg to mono 16 kHz WAV: 16,119,886 bytes, SHA-256 `8f697e3fa1f46cef73685b19143cf6be21f0cc0d0b61a4be3230a824cdd41f61`. (Initial GPU float16 attempt failed; faster-whisper `small.en` cached model was run on CPU int8 via numpy input because installed PyAV lacked the `metadata_errors` argument.)
- Machine transcript produced 25 Dec 2026: text file 10,377 bytes SHA-256 `2415f33a5275c7519c99736e071a0e5c36b22632e4158918b0b0187fb3412be8`; JSON with word timestamps SHA-256 `f7b17568b0da2040da9b4895fb94582f29b12de2570d8e6c470013fee79746f5`. Not verbatim; not manually verified against audio.
- Key segments: 5:39–6:21 (338.9–380.9 s): Edwards's favorable 2009 account, adding “very helpful,” “no indication whatsoever … involved in anything untoward whatsoever,” “good information that checked out,” and “we didn't have to take a deposition of him.” 6:21–6:52 (380.9–412.5 s): Edwards says he had heard the rumor that Epstein was kicked out of Mar-a-Lago for allegedly trying to pick up someone's daughter, chased it down as far as he could, **“never was able to confirm it,”** and did not know whether it was Trump himself “as opposed to a manager there.” New note: `BRADLEY-EDWARDS-2018-INTERVIEW.md`.
- 2009 *Palm Beach Daily News* article still not located; additional web queries (`"Palm Beach Daily News" "July 30, 2009" OR "July 31, 2009" Epstein Trump Mar-a-Lago Dargan`, etc.) produced no article carrying the exchange.

**Output:** added `BRADLEY-EDWARDS-2018-INTERVIEW.md`; updated `2009-EMAIL-AND-MARALAGO-BAN.md`, `REPORT.md`, `EVIDENCE_INDEX.md`, `NETWORK_MAP.md`, `PRIORITY_RESEARCH_QUEUE.md`, `EXTERNAL_REPOSITORY_SEARCH.md`, `BIRDSEYE_GAP_REVIEW.md` and `SEARCH_LOG.md` (§13). No new EFTA IDs; `SOURCE_HASHES.csv` remains 32 rows. No victim/witness identities added; no redactions reversed; no private individuals contacted; no paywall bypass (WSJ/Oversight etc. accessed only through public pages or official downloads).

---

## 14. Follow-up 4: original 2018 video archive, transcript cross-check, full WSJ reprint, 2007 Page Six, HJC report images and Mar-a-Lago record fragments (25 Dec 2026)

**Original 2018 Bradley Edwards video archive.**
- Bitchute `https://www.bitchute.com/video/Yqb59n69Z80/` (HTTP 200): title “Attorney Bradley Edwards Explains the Latest on Jeffrey Epstein's Prosecution”; uploader TheConsciousResistance; upload date **2018-12-05**; 503 s; 640×360 h264/aac. yt-dlp info JSON 3,182 bytes SHA-256 `501a957e791b4d0acaa252eb5f7be72fcb69e776fa012d36d7f525133e7948ca`; downloaded MP4 46,336,197 bytes SHA-256 `b42285864b162aa07d538374c291ff0e44fcff62827fe39502a13eff1dec4d01`; extracted 16 kHz mono WAV 16,120,300 bytes SHA-256 `719e2379f9ab0190c2a94a27deab8cd61b3d29ed6fc273f298cf052c3475fd3b`; saved HTML 10,882 bytes SHA-256 `f5f4d079d4b9a3de229a2d2506a39e4c1d8c0b976f6df37eba3b507175151f5d`. Wayback capture 2021-12-10 `https://web.archive.org/web/20211210055116/https://www.bitchute.com/video/Yqb59n69Z80/`.
- YouTube `https://www.youtube.com/watch?v=Yqb59n69Z80`: upload date **2018-12-04**, uploader @consciousresistance, duration 503.78 s, 854×480; MP4 54,431,184 bytes SHA-256 `b80e88fb76d1522cd4abfdc5084f84e44bbf9af4fedf788f2e8865b9b19fa016`; WAV 16,121,042 bytes SHA-256 `c0e0952db0abb77d1329879a5730d122017c9e630e2ad89608876b8e08a8adff`.
- Article Wayback: CDX for `theconsciousresistance.com/2018/12/attorney-bradley-edwards-explains-the-latest-on-jeffrey-epsteins-prosecution/` begins **2019-08-20**; that capture (111,641 bytes HTML, SHA-256 `a966d31a2f013db49631c48e7ab2b19a09580c7add4c48324b8d59599495aedc`) embeds `https://www.bitchute.com/embed/Yqb59n69Z80/`. Current slug `attorney-bradley-edwards-epstein/` captures (2024–2026) embed VoluntaryTube `539c1db0-c306-48ee-a70a-6e6eab806ef8`. The Bitchute description's “Details” link points to a related 4 Dec 2018 article `2018/12/jeffrey-epstein-settles-out-of-court-in-civil-trial-to-avoid-release-of-new-info/` (published 2018-12-04T19:58:42Z; earliest capture 2018-12-08; no embedded video, links to the YouTube channel). No DTube/PeakD/IPFS copy located; no 2018 capture of the interview article found.
- Audio identity: Bitchute vs YouTube waveform correlation 0.9992; VoluntaryTube vs Bitchute best lag 102 samples (6.4 ms), aligned waveform correlation 0.9981 over 330–420 s (0.9957–0.9994 across sampled 30-s windows); envelope correlation 0.974 before alignment. Same recording.

**Transcript cross-verification (machine, not human).**
- Second `small.en` pass on the Bitchute/YouTube WAV: text 10,427 bytes SHA-256 `1bb00c3a5ad9df6000e560754d2f8de751405047cbcc5267efd037060e340609`; JSON 154,061 bytes SHA-256 `69592486206e8656204ade700a3aff0e12f3b46a48968b6b7bf3b144b0128631`.
- `base.en` pass on a 330–420 s Bitchute excerpt: `key_330_420.wav` 2,880,044 bytes SHA-256 `b8ced1b99701d04ab21892d0554f8915dded0f89bf26f3e20b1fe9891553868b`; transcript 1,728 bytes SHA-256 `235a147be52c223f8e614fd47dafee94799ddf0c29a3e2dc89260016a265f82e`.
- Comparison: VoluntaryTube 115 segments / 1,722 tokens; YouTube/Bitchute 116 / 1,729; 1,712 tokens matched; token-sequence similarity 0.9922; 30-s windows 0.994–1.000 (0–300 s) and 0.90–0.95 (300–510 s). Key passages agree: “served a lot of subpoenas on a lot of people”; “very helpful … gave no indication whatsoever that he was involved in anything untoward whatsoever … good information that checked out … didn't have to take a deposition of him. That was in 2009”; “I've definitely heard that … I don't know that it was Trump himself as opposed to a manager there … heard the rumor that Epstein was kicked out of there for allegedly trying to pick up somebody's daughter … chase that down as far as I could and never was able to confirm it.” Variants: VoluntaryTube “served a lot of people” and “I was in 2009”; `base.en` spurious “so it's a beautiful credit.” **No human listening check**; VoluntaryTube API returned no captions; YouTube auto-subtitle download returned HTTP 429.

**WSJ 30 Dec 2025 full text via Pulitzer finalist page.**
- `https://www.pulitzer.org/finalists/wall-street-journal-work-led-khadeeja-safdar-and-joe-palazzolo` retrieved through rendered webfetch (plain `requests` to pulitzer.org returned HTTP 403; the WSJ page itself returned HTTP 401 and was not accessed). Article “The Incident That Prompted Trump to Ban Epstein From Mar-a-Lago's Spa,” dated “December 30, 2025,” By Joe Palazzolo, Rebecca Ballhaus and Khadeeja Safdar; 1,633 words; local text 10,206 bytes SHA-256 `56f3c8a2350562f00b0d2dcda8249d92ef18ed13f5bf0c1b608d06c24957dce6`. Text runs from headline to closing sentence (“…wanted to make extra money”); no explicit “excerpt” label, not certified against the paywalled WSJ page.
- Substance: former Mar-a-Lago and Epstein employees; club sent spa employees—usually young women—to Epstein's nearby mansion for years; Epstein was not a dues-paying member but Trump told staff to treat him like one; Epstein had a spa account where Maxwell booked; house calls halted in 2003 after an 18-year-old beautician complained Epstein pressured her for sex; a manager sent Trump a fax urging a ban; Trump called it a good letter and said kick him out; the beautician told the club's HR team; not reported to Palm Beach police; article says the **spa** banned Epstein and Maxwell in 2003; four other Mar-a-Lago employees appear in Epstein's address book; White House called the report “fallacies and innuendo.” Underlying interviews, notes, fax and complaint not public.

**New York Post Page Six, 15 Oct 2007.**
- `https://pagesix.com/2007/10/15/sex-case-victims-lining-up/` HTTP 200; local HTML 534,151 bytes SHA-256 `aa8d10a3f56c9f31fce6c737877fd3e328dccc799e181a7524eb796f0dab6c4f`. “the Mar-a-Lago Club in Palm Beach last night confirmed a Web site report that Epstein has been banned there”; unnamed source (spa, girls, father of an 18-year-old masseuse); “Epstein denies he is banned from Mar-a-Lago and says, in fact, he was recently invited to an event there.” Factiva print in `EFTA02811008` PDF pp. 2–3 (45-page JPMorgan exhibit; PDF p.2 is a 23 Oct 2007 JPMorgan email forwarding articles). Attributed press report, not a club record.

**HJC report PDF image captions.**
- Official 53-page PDF 1,468,109 bytes SHA-256 `9df6a14af1c73ee4c52adae883c9510d823c4dae842e6177a0ddb617e6828435`. Rendered pages inspected: PDF p.40 (printed 39) image captioned “Improperly redacted email from Jack Goldberger to Jeffrey Epstein and Attorney Robert D. Critton from October 14, 2009” (shows redacted page with black box); PDF p.41 (printed 40) image captioned “Recreation of email from Jack Goldberger to Jeffrey Epstein and Attorney Robert D. Critton from October 14, 2009. Only emails and phone numbers are redacted.” prints “Burt Lemke” and “Mara Lago.” Body text: “It is recreated in an unredacted form below.” Not an unredacted original image.

**Mar-a-Lago records in public DOJ releases (related fragments only).**
- Read via epstein-data corpus API on 25 Dec 2026: `EFTA00029389` (12 Feb 2015 Mar-a-Lago HR letter: historical employment records for 1999–2001 no longer available; a redacted name appears on a 2000 spreadsheet listing terminated employees, first/last name only; no confirming identifiers); `EFTA00010243` (5 Oct 2021 SDNY trial subpoena in *United States v. Maxwell*, 20 Cr. 330, for testimony and employment records relating to a redacted person); `EFTA00078518` (17 Nov 2021 subpoena adding HR Directors' contact info and personal appearance); `EFTA00087613` (4 pp., Sept–Oct 2021 SDNY–Mar-a-Lago counsel emails re custodian/spreadsheet); `EFTA00078510` (8 pp., Oct–Nov 2021 emails; pre-2007 HR director no longer with club); `EFTA00159878` (9 Sep 2021 call note: HR witness at club since 2007 cannot authenticate spreadsheet found on HR drive); `EFTA00159883` (8 Nov 2021 call note: same witness, described as about 9 years at club, does not know who prepared record; not regularly created); `EFTA02791404` p.18 (Maxwell 22 Apr 2016 deposition, transcript p.17: not a member; visited; “pretty sure” in 2000); `EFTA02841117` pp. 8–33 (8 Dec 2021 Maxwell trial transcript pp. 1713–1738: argument/testimony on Mar-a-Lago personnel action notice and benefit forms; court noted nothing in records appeared to support employment at Mar-a-Lago); `EFTA01187465` pp. 7–8 and `EFTA01093549` pp. 28–29 (21 Sep 2010 Edwards affidavit/SOF: “learned through a source” Trump banned Epstein from Mar-a-Lago because Epstein sexually assaulted an underage girl at the club). None is the membership registry/“Account closed 10/07” log, 2003 complaint/fax/HR file or 2007 incident record.

**2009 Palm Beach Daily News article and unredacted email status.**
- Wayback CDX for `palmbeachdailynews.com/news/content/news/2009/07/*` (56 unique status-200 URLs) and homepage capture 2009-08-09: 20 candidate rows inspected; no archived July 29–31 article carrying the Dargan–Trump exchange. PBN 2009 Epstein URLs located (July 13, 15, 21, etc.) are other stories; the 2009/08/20 `MaralagoSuitAugust.html` capture (retrieved on retry) is “Former member sues Mar-a-Lago seeking return of deposit,” unrelated to the exchange. No article located.
- `EFTA00740636` API re-check 25 Dec 2026: 2 pages; page 1 still redacted after “Following was discussed:”; page 2 is the Atterbury Goldberger & Weiss confidentiality footer (`EFTA00740637`). No unredacted official DOJ copy; HJC PDF has only redacted image + recreation; no official/public unredacted original image located.

**Counts run (epstein-data `/count`, 25 Dec 2026):**
| Query | Docs / pages |
|---|---:|
| `"not a member" AND "Epstein" AND "Trump"` | 9 / 30 |
| `"Dargan" AND "Trump" AND "Epstein"` | 24 / 49 |
| `"Michele Dargan" AND "not a member"` | 7 / 24 |
| `"Trump" AND "not a member" AND "Mar-a-Lago"` | 7 / 28 |
| `"would not confirm or deny"` | 8 / 33 |
| `"He's banned"` | 0 / 0 |
| `"we will get the official word"` | 7 / 8 |
| `"Palm Beach Daily News" AND "Trump" AND "Mar-a-Lago"` | 11 / 11 |
| `"Palm Beach Daily News" AND "Trump" AND "Mar-a-Lago" AND "2009"` | 9 / 9 |
| `"Palm Beach Daily News" AND "ban" AND "Epstein"` | 5 / 5 |
| `"Palm Beach Daily News" AND "banned" AND "Epstein"` | 6 / 12 |
| `"Mar-a-Lago" AND "human resources"` | 18 / 24 |
| `"Mar-a-Lago" AND "HR director"` | 1 / 1 |
| `"Mar-a-Lago" AND "terminated employees"` | 2 / 2 |
| `"Mar-a-Lago" AND "employment records"` | 25 / 26 |
| `"Mar-a-Lago" AND "2003" AND "Trump"` | 26 / 33 |
| `"Mar-a-Lago" AND "2007" AND "Trump"` | 31 / 38 |
| `"Mar-a-Lago" AND "fax" AND "manager"` | 15 / 15 |
| `"Mar-a-Lago" AND "manager" AND "ban"` | 3 / 3 |
| `"Mar-a-Lago" AND "registry" AND "membership"` | 1 / 1 |
| `"Mar-a-Lago" AND "membership" AND "2007"` | 0 / 0 |
| `"Mar-a-Lago" AND "membership" AND "2003"` | 0 / 0 |
| `"Mar-a-Lago" AND "kicked"` | 17 / 17 |
| `"Epstein" AND "Mar-a-Lago" AND "expelled"` | 0 / 0 |
| `"Epstein" AND "Mar-a-Lago" AND "never asked"` | 2 / 2 |
| `"Epstein" AND "Mar-a-Lago" AND "account" AND "closed"` | 6 / 6 |
| `"Epstein" AND "banned" AND "Mar-a-Lago" AND "2007"` | 7 / 7 |
| `"Epstein" AND "banned" AND "Mar-a-Lago" AND "2003"` | 2 / 2 |

**Output:** updated `BRADLEY-EDWARDS-2018-INTERVIEW.md`, `2009-EMAIL-AND-MARALAGO-BAN.md`, `EXTERNAL_REPOSITORY_SEARCH.md`, `REPORT.md`, `EVIDENCE_INDEX.md`, `PRIORITY_RESEARCH_QUEUE.md`, `NETWORK_MAP.md`, `BIRDSEYE_GAP_REVIEW.md` and `SEARCH_LOG.md` (§14). Added first-time dossier references `EFTA00010243`, `EFTA00159878`, `EFTA00159883`, `EFTA02791404`, `EFTA01187465`, `EFTA01093549`; none hashed. `SOURCE_HASHES.csv` remains 32 rows. No victim/witness identities added; no redactions reversed; no private individuals contacted; no paywall bypass or unauthorized access. No human listening check of the Edwards audio was performed; original unredacted email, registry, 2003 complaint/fax/HR file, 2007 incident records and 2009 PBN article remain unobtained.
