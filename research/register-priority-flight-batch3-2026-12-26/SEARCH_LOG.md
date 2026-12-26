# Search log — register priority flight batch 3 (26 December 2026)

**Subjects:** Cher (73), Jay Lefkowitz (177), Bill Richardson (267), John Phelan (239), Steve Bannon (20). Selected as the next five entries from `research/named-persons-register-sweep-2026-12-25/REPORT.md` §4.1 after batches 1 and 2; Cher had been held back for a dedicated name-noise check, and the other four are the highest merged flight-index counts among the rest (6, 6, 4, 3, with the 6-count tie ordered by corpus volume).

## APIs and method

- `https://epstein-data.com/api/corpus/search?q="NAME"&limit=10` and `/api/corpus/count` (via the 25–26 Dec 2026 register sweep snapshot).
- `https://epstein-data.com/api/corpus/flights/person/{NAME}` (26 Dec 2026 snapshot) — **note:** this endpoint performs substring/fuzzy passenger-name matching (demonstrated by the Cher false positives below).
- `https://epstein-data.com/api/corpus/document/{ID}/{page}` for selected pages (0-based page index); pages were fetched and read as text.
- Targeted corpus queries included: `"Cher" AND singer`, `"Cher" AND Sonny`, `"Cher" AND Madonna`, `"Cher" AND Epstein`, `"Cher" AND Bono`, `"Cherilyn"` (0 results); `"Jay Lefkowitz" AND "Non-Prosecution"`, `"Lefkowitz" AND "bar mitzvah"`, `"Lefkowitz" AND "helicopter"`, `"Lefkowitz" AND "heli"`, `"Jay Lefkowitz" AND "2011"`, `"Jay Lefkowitz" AND "2016"`; `"Bill Richardson" AND Giuffre`, `"Bill Richardson" AND "Santa Fe"`, `"Richardson" AND "Necker"`, `"Gov Richardson is here"`, `"Richardson" AND "Wolff"`, `"Richardson" AND "Zorro"`; `"John Phelan" AND Epstein`, `"Phelan" AND Cayne`; `"Bannon" AND "Ritz"`, `"Bannon" AND "trip"`, `"Bannon" AND "island" AND "2019"`, `"Bannon" AND "helicopter"`, `"Bannon" AND "Epstein" AND "film"`, `"Steve Bannon" AND "film" AND "island"`.
- Public reporting used for context only; sources listed in `EVIDENCE-INDEX.md`. The DOJ Section 3 report PDF was downloaded and text-extracted locally to confirm the five names on pp. 4-5 and the pp. 3-4 caveat.
- Public pages that blocked direct retrieval were not bypassed: CNN's 6 Feb 2026 article returned HTTP 451 to the fetcher and its contents are cited through Navy Times/Military Times' 6 Feb 2026 report; the Financial Times and New York Times items were available only as search-result headlines/snippets and are labelled accordingly.

## Sweep counts (snapshot from the 25 Dec 2026 register sweep)

| Entry | Best variant | Corpus docs / pages | Flight-index count |
|---|---:|---:|---:|
| 73 Cher | Cher | 265 / 455 | 25 (all false positives) |
| 177 Lefkowitz, Jay | Jay Lefkowitz | 1,447 / 3,080 | 6 |
| 267 Richardson, Bill | Bill Richardson | 955 / 1,076 | 6 |
| 239 Phelan, John | John Phelan | 4 / 15 | 4 |
| 20 Bannon, Steve | Steve Bannon | 2,150 / 3,177 | 3 |

## Flight-index profiles (API snapshot, 26 Dec 2026)

- **Cher:** 25 rows, 1995–2018 (1995:1, 1996:4, 1998:2, 2000:2, 2001:1, 2004:1, 2005:2, 2013:1, 2014:1, 2017:2, 2018:8). **Every row** matches a different passenger whose surname/string contains "cher" (Cheree, Ira Zscherman/Zicherman, Cheri Krape, Chori Krove, Cheri Lynch, Manuela Stitcher, Arnie Glimcher, Huttenlocher, Hubacher, Kocherha, "marcher…"). No row has a passenger named "Cher"; the 25-row count is not usable as a Cher signal.
- **Lefkowitz:** 6 rows, 2007–2008 (2007:3, 2008:3). Rows resolve to a duplicated 12 Sep 2007 TEB↔PBI round trip (Gerald Lefcourt and Jay Lefkowitz; "NO JE ONBOARD" notation) and an 11–12 Mar 2008 TEB→IAD→TEB round trip with Epstein; the 6 Sep 2007 row cites the 12 Sep 2007 PBI→TEB manifest (date inconsistency).
- **Richardson:** 6 rows, 1999–2003 and 2011. Five rows are third-party epsteinexposed Santa Fe legs (SAF→PBI 8 Nov 1999; SAF→TEB 2 Aug 2001; TEB→SAF 22 Nov 2002; SAF→PBI 6 Dec 2002; TEB→SAF 5 Nov 2003) listing Epstein, Maxwell, Sarah Kellen and (2003) Nadia Marcinkova; the sixth is the 7 Jan 2011 `?→STT` helicopter row (Brian Condit, Epstein, Governor Bill Richardson).
- **Phelan:** 4 rows, Feb–Mar 2006. Two legs (27 Feb 2006 JFK→EGGW/LTN; 3 Mar 2006 EGGW/LTN→JFK) each duplicated across two source variants.
- **Bannon:** 3 rows, 2019: 2 Apr 2019 (from the House Oversight scheduling email "steve bannon plus 1 will travel with us"), and two records of the 4 May 2019 IAD→STT / NEWYORK→STT commercial itinerary (on hold, unconfirmed).

## Limits and handling

- Merged flight-index counts are not exhibit-verified. In this batch two counts were shown to be artefacts: Cher = substring matching by the person endpoint; Phelan = two legs counted twice. Lefkowitz's rows double-count at most three trips and carry conflicting "NO JE ONBOARD" notations; Bannon's rows are reservations/plans, not completed-flight records; Richardson's five pre-2004 rows rest on the third-party index only.
- Cher's corpus count includes ordinary French *cher/chère*, OCR fragments and incidental cultural references; "Cher" targeted searches found no direct Epstein correspondence or flight listing for the singer.
- No private individuals contacted; no redactions reversed; no filings/referrals; no victim/witness identities beyond those already public in court exhibits reproduced; no graphic abuse details.
- Remaining queued after this batch: 12 flight-priority entries and 43 high-volume entries from the register sweep.
