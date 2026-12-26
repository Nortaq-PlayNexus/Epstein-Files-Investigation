# Search log — register high-volume batch 6 (26 December 2026)

**Subjects:** Michael Wolff (343), Peter Thiel (328), Daniel Siad (305), Elon Musk (216), Barack Obama (224), David Boies (43). Selected as the first six entries on the high-volume queue in `research/named-persons-register-sweep-2026-12-25/REPORT.md` §4.2 (entries with >=200 exact-name corpus documents and no flight-index hit in the 25 December sweep), ranked strictly by exact-name corpus volume.

## APIs and method

- `https://epstein-data.com/api/corpus/search?q=...&limit=...` and `/api/corpus/document/{ID}/{page}` (0-based page index) on 26 December 2026.
- Sweep counts taken from `REGISTER-SWEEP.csv` (25 December snapshot): exact-name document counts and tested variants ("Wolff, Michael" 113 / "Michael Wolff" 5,676; "Thiel, Peter" 26 / "Peter Thiel" 2,407; "Siad, Daniel" 10 / "Daniel Siad" 1,880; "Musk, Elon" 30 / "Elon Musk" 1,215; "Obama, Barack" 6 / "Barack Obama" 1,106; "Boies, David" 46 / "David Boies" 1,097).
- `https://epstein-data.com/api/corpus/flights/person/{NAME}` for exact names and variants: Michael Wolff, Wolff, Peter Thiel, Thiel, Daniel Siad, Amar Siad, Siad, Elon Musk, Musk, Barack Obama, Obama, David Boies, Boies.
- Address-book production `EFTA02846578` (95 pages, indices 0–94) fetched and scanned page by page for the substrings wolff, thiel, siad, musk, obama and boies: 0 hits for each.
- Document pages fetched and read in batches; cached locally for this review (lists in `EVIDENCE-INDEX.md`).
- Targeted corpus queries included:
  - Cross-name/DOJ list: substring checks of extracted DOJ Section 3 report pages (`doj_s3_p1.txt`–`doj_s3_p6.txt`) for wolff, thiel, siad, musk, obama, boies.
  - Wolff: `"Michael Wolff" AND Epstein`, `"Michael Wolff" AND "strateg"`, `"Wolff" AND "Epstein" AND "media"`, `"Wolff" AND "interview"`, `"Wolff" AND "Trump" AND Epstein`, `"Wolff" AND "Bannon"`, `"Wolff" AND "Fire and Fury"`, `"Wolff" AND "2019" AND "Epstein"`, `"Wolff" AND "recordings"`, `"Wolff" AND "FBI"`, `"Wolff" AND "Epstein" AND "dinner"`, `"Wolff" AND "2011"`, `"Wolff" AND "2013"`, `"Wolff, Michael" AND "address"`, `"Wolff" AND "black book"`, `"let him hang himself"`, `"craft an answer"`, `"finish him" AND Wolff`, `"opportunity to come forward this week"`, `"Trump said he asked me to resign"`.
  - Thiel: `"Peter Thiel" AND Epstein`, `"Thiel" AND Epstein AND lunch`, `"Thiel" AND "Maxwell"`, `"Thiel" AND "island"`, `"Thiel" AND "Epstein" AND "2019"`, `"Thiel" AND "island" AND "2016"`, `"Thiel" AND "2014" AND "schedule"`, `"Thiel" AND "2018"`, `"Thiel" AND "DAF"` (0), `"Thiel" AND "that was fun"`, `"Thiel" AND "see you in 3 weeks"`, `"Thiel" AND "November" AND "island"`, `"Thiel" AND "Caribbean"`, `"Thiel" AND "May 19"`, `"Thiel" AND "2016" AND "December"`, `"Thiel" AND "2015" AND "island"`, `"Thiel" AND "2018" AND "December"`, `"Thiel" AND "LA"`, `"Thiel" AND "Los Angeles"`, `"visit me Caribbean"`, `"Dec visit"`, `"Thiel" AND "Valar"`, `"Thiel" AND "Founders Fund"`, `"Thiel" AND "40 million"`, `"Thiel" AND "great friend"`, `"Thiel" AND "dietary"`, `"Thiel" AND "address book"`, `"Thiel" AND "black book"` (0 for book query).
  - Siad: `"Daniel Siad" AND Epstein`, `"Siad" AND Maxwell`, `"Siad" AND model`, `"Siad" AND "Brunel"`, `"Siad" AND "fashion"`, `"Siad" AND "younger"`, `"Siad" AND "girls"`, `"Siad" AND "2009"`, `"Siad" AND "2010"`, `"Siad" AND "2016"`, `"Siad" AND "payment"`, `"Siad" AND "Skype"`, `"Siad" AND "25"`, `"Siad" AND "accountant"` (0), `"Siad" AND "black book"` (0), `"Amar Siad"`, `"Daniel Amar Siad"`, `"Daniel Siad"` (variant count).
  - Musk: `"Elon Musk" AND Epstein`, `"Musk" AND Maxwell`, `"Musk" AND island`, `"Musk" AND "island" AND Epstein`, `"Musk" AND "2013" AND Epstein`, `"Musk" AND "2014" AND island`, `"Elon" AND "Epstein"`, `"Musk" AND "peaceful island"`, `"peaceful island"`, `"Musk" AND "heli"`, `"Musk" AND "December" AND "island"`, `"Musk" AND "2017"`, `"Musk" AND "2018"`, `"Musk" AND "2019"`, `"Musk" AND "Talulah"`, `"Musk" AND "dinner"`, `"Musk" AND "St Bart"`, `"Musk" AND "St. Bart"`, `"Musk" AND "Christmas"`, `"Musk" AND "2012"`, `"Musk" AND "2015"`, `"Musk" AND "December 6"` (0), `"Musk" AND "Dec. 6"`, `"Musk" AND "breakfast"`, `"wildest party"`, `"Probably just Talulah"`, `"how many people will you be for the heli"`, `"Musk, Elon"`, `"Musk" AND "black book"` (0), `"Musk" AND "address book"`, `"Musk" AND "great friend"` (0).
  - Obama: `"Barack Obama" AND Epstein`, `"Obama" AND Maxwell`, `"Obama" AND "black book"`, `"Obama" AND "flight"`, `"Obama" AND "island"`, `"Obama" AND "Epstein" AND "email"`, `"Obama" AND "Ruemmler"`, `"Obama" AND "invite" AND "island"`, `"Obama" AND "Wolff"`, `"Obama" AND "Joi"`, `"Obama" AND "2017"`, `"Obama, Barack"`, `"Obama" AND "Epstein" AND "e-mail"`-equivalents via `"Obama" AND "Epstein" AND "email"`.
  - Boies: `"David Boies" AND Epstein`, `"Boies" AND Epstein`, `"Boies" AND Maxwell`, `"Boies" AND Giuffre`, `"Boies" AND "Dershowitz"`, `"Boies" AND "Epstein" AND "2019"`, `"Boies" AND "Epstein" AND "email"`, `"Boies" AND "wrote:"`, `"Boies" AND "island"`, `"Boies" AND "flight"`, `"Boies" AND "black book"`, `"Boies" AND "meeting" AND "Epstein"`, `"Boies" AND "Weinstein"`, `"Boies" AND "Schiller" AND "Epstein" AND "2019"`, `"Boies" AND "Epstein" AND "dinner"`, `"dboies"`, `"Boies" AND "jeevacation"`, `"Boies" AND "great friend"` (0).
- Public reporting was consulted for context only; sources listed in `EVIDENCE-INDEX.md`. Pages that blocked or truncated retrieval were not bypassed: AFP fact-check returned HTTP 403 to automated fetch and was read only through its search-result title/snippet; the New York Times June 2025 and January 2026 articles and the New York Post February 2026 article were read via search-result extracts and secondary summaries (CNBC, Stanford Daily, Boston.com); the Washington Monthly interview was available only as a search-result extract. BBC, ABC, Al Jazeera, Guardian, CNBC, PBS NewsHour, Lead Stories, Snopes, Courthouse News and Stanford Daily were fetched and read as text. The Lead Stories and Snopes pages are fact-checks of viral claims; they are labelled as such.

## Sweep counts (25 Dec 2026 snapshot) and flight-index variants

| Entry | Best variant | Corpus docs / pages | Sweep flight count | Re-queried exact-name flight count | Surname-only query |
|---|---:|---:|---:|---:|---|
| 343 Wolff, Michael | Michael Wolff | 5,676 / 5,835 | 0 | 0 | Wolff: 0 |
| 328 Thiel, Peter | Peter Thiel | 2,407 / 2,586 | 0 | 0 | Thiel: 0 |
| 305 Siad, Daniel | Daniel Siad | 1,880 / 2,166 | 0 | 0 | Siad: 8 rows, all substring collisions with another traveller's surname, not Daniel Siad |
| 216 Musk, Elon | Elon Musk | 1,215 / 1,298 | 0 | 0 | Musk: 4 rows, travel arranged by Kimbal Musk's travel office for an unspecified traveller (`EFTA01805574`), not Elon Musk |
| 224 Obama, Barack | Barack Obama | 1,106 / 1,660 | 0 | 0 | Obama: 0 |
| 43 Boies, David | David Boies | 1,097 / 1,760 | 0 | 0 | Boies: 0 |

The sweep table retains the original 25 December counts; the variant findings for Siad and Musk are recorded in the batch 6 report and evidence index.

## DOJ Section 3 report name-list checks (extracted pages)

- p. 4: "Boies, David".
- p. 5: "Siad, Daniel"; "Musk, Elon"; "Obama, Barack" (and "Obama, Michelle").
- p. 6: "Wolff, Michael"; "Thiel, Peter".
- Caveat: the report's p. 3 states names appear in a wide variety of contexts, including press reporting unrelated to the Epstein/Maxwell matters, and the list is not an allegation, contact, client or flight list.

## Address-book scan (`EFTA02846578`, 95 pages)

- Pages 0–94 fetched (0 errors) and searched for wolff, thiel, siad, musk, obama, boies: 0 hits for each. Other address-book productions were not re-scanned in this batch; corpus queries for "Wolff, Michael" AND address, "Siad, Daniel", "Musk, Elon", "Thiel, Peter", "Obama, Barack", "Boies, David" did not return `EFTA02846578` or another address-book page for these names.

## Public sources consulted

- DOJ Section 3 Report to Congress (14 Feb 2026) extracted pages.
- Wolff: Guardian (1–2 Nov 2024); Washington Monthly (20 Jul 2025, search extract); ABC News (12 Nov 2025); BBC News (14 Nov 2025); Al Jazeera (14 Nov 2025); New York Post (5 Feb 2026, search extract).
- Thiel: New York Times (4 Jun 2025, search extract/summaries); PBS NewsHour (Nov 2025, search extract); BBC News (19 Nov 2025); Stanford Daily (5 Feb 2026); CNBC (9 Feb 2026).
- Siad: Guardian (26 Feb 2026); House Oversight majority staff report (10 Nov 2026, via repository review §23.1); CNN (13 Jun 2026, via repository review §23.1).
- Musk: PBS NewsHour (3 Feb 2026); Lead Stories (2 Feb 2026, and its 31 Jan 2026 companion via link); secondary quote of 31 Jan 2026 X post (search extract).
- Obama: Snopes (22 Dec 2026); AFP Fact Check (search extract; page 403).
- Boies: Courthouse News Service (11 Aug 2026); corpus copies of 2016 Bloomberg Law/ALM article and 2017 NYT letter.

## Limits and handling

- Merged flight-index counts are not exhibit-verified. Exact-name counts are 0 for all six; the surname-only Siad and Musk rows are false positives and are not travel records for the subjects.
- No private individuals were contacted; no redactions were reversed; no filings or referrals were made.
- No private contact details, bank-account numbers, non-public victim/witness identities or graphic abuse detail are reproduced. Model/woman names, photographs, ages and contact details from the Siad Skype/email logs are omitted; the complainant in the 2026 French rape allegation is not named; the survivor who wrote the 2017 New York Times letter is not named; personal identifiers in FBI briefing emails are not reproduced.
- Allegations by Maxwell's defense, Dershowitz, the 2026 French complainant/Le Parisien account, and Epstein's own statements are labelled as allegations/statements, not findings; fact-checked viral claims are labelled false.
- Remaining queue after this batch: 37 high-volume entries (next by exact-name corpus volume: Hillary Clinton 1,061; Audrey Strauss 887; Alison Moe 833; Richard Branson 757; Marie Villafana 747; Bono 739) and the moderate/low-volume entries from the register sweep.
