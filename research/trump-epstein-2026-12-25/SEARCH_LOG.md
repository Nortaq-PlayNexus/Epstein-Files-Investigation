# Search Log — Donald Trump / Epstein-Maxwell records

**Date of searches:** 25 December 2026 (UTC)  
**Primary full-text index:** `https://epstein-data.com/api/corpus` — self-described 1,416,831 documents / 2,915,593 pages. Counts from `/count`; page text from `/document`; flight index from `/api/corpus/flights/person/...` (15,264 flights, 1991-04-25 to 2020-11-12).  
**Secondary discovery index:** `https://api.epsteingraph.com` — person page `donald-trump`; document search; used for discovery/CMS context only.  
**Scope caution:** “Trump” counts include family members, businesses, news, and political coverage; they are not relationship or wrongdoing counts. This audit reviewed core primary records through the existing Supplementary dossiers and the PDFs hashed here, and adds a targeted flight-index cross-check.

**Post-audit note (25 Dec 2026):** additional gap-review queries and the corrected flight-index reading are in `BIRDSEYE_GAP_REVIEW.md` and §8 below; the 32 hashes in `SOURCE_HASHES.csv` were not expanded for the new records.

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

The 11 `"Trump"` rows include two entries naming **"Donald J. Trump"** (1993-04-23 TEB→PBI; 1993-04-26 PBI→TEB) omitted by the `Donald Trump` endpoint. Rows: 1993-04-23, 1993-04-26, 1993-10-11, 1993-10-17, 1994-05-15 (PBI→DCA), 1994-05-15 (DCA→TEB), 1995-08-13, 1997-01-05, 1997-07-19, 1997-12-06, 1998-07-10. Three flights (all 1997–1998) carry a flight-level `primary` tag, but only **1997-01-05** has a `primary` passenger attestation naming Trump; on 1997-12-06 and 1998-07-10 the primary attestation lists other passengers without Trump, so Trump appears only via `epsteinexposed`. The 1993–1995 rows rely on `dleerdefi` / `epsteinexposed` transcriptions. Maxwell is listed on 3 of the 7 1993–1995 rows; there is no 1996 row. This does **not** reconcile EFTA00028716's "at least eight flights 1993-1996, at least four with Maxwell."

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
- The merged flight index is derivative; 3 of 11 rows carry a flight-level `primary` source tag, but only 1 row (1997-01-05) has a `primary` attestation naming Trump. Do not treat 11 as a final flight count.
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
