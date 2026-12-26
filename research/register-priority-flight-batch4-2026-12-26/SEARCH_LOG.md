# Search log — register priority flight batch 4 (26 December 2026)

**Subjects:** Brett Ratner (259), Noam Chomsky (74), Terje Rod-Larsen (269), John Brockman (56), Edgar Bronfman (57), Peter Soros (309). Selected as the remaining six entries from `research/named-persons-register-sweep-2026-12-25/REPORT.md` §4.1 with the highest merged flight-index counts (3 and 2 hits) after batches 1–3; the 6 entries with 1 hit remain for the next batch.

## APIs and method

- `https://epstein-data.com/api/corpus/search?q="NAME"&limit=10` and `/api/corpus/count` (via the 25–26 Dec 2026 register sweep snapshot).
- `https://epstein-data.com/api/corpus/flights/person/{NAME}` (26 Dec 2026 snapshot), including the per-row source tags (`epsteinexposed`, `carstensen`, `cbp_border`, `ho_vision`, `scheduling_emails`, `eticket_orbitz`, `primary`). **Rows whose only passenger source is `epsteinexposed` were treated as unverified third-party index attributions.**
- `https://epstein-data.com/api/corpus/document/{ID}/{page}` for selected pages (0-based page index). For `EFTA02727130` (367-page scanned CBP/flight-log compilation cited for Peter Soros's first 2000 leg) all 367 pages were fetched and text-searched locally; none contained a legible "Soros"/"Soro" match in the OCR text.
- Targeted corpus queries included: `"Brett Ratner" AND Epstein`, `"Ratner" AND flight`, `"sitting next to Brett"`, `"Brett says hi"`, `"ratner thought"`; `"Noam Chomsky" AND Epstein`, `"Chomsky" AND island`, `"Chomsky" AND flight`, `"putrid press"`, `"hysteria that has developed about abuse of women"`, `"vultures" AND Chomsky`, `"Noam Chomsky" AND Zorro`, `"Chomsky" AND Phoenix AND 2015`; `"Terje Rod-Larsen" AND Epstein`, `"Rod-Larsen" AND IPI`, `"Rod-Larsen" AND loan`, `"Rod-Larsen" AND will`, `"Roed-Larsen" AND children`; `"John Brockman" AND Epstein`, `"Brockman" AND Edge`, `"Brockman" AND conference`, `"women are all weak"`, `"old conferences did not care about diversity"`, `"Me-Too is not going away"`; `"Edgar Bronfman" AND Epstein`, `"Bronfman" AND Accretive`, `"Bronfman" AND "St. Joe"`, `"Bronfman" AND "fund raising"`; `"Peter Soros"`, `"Peter Soros" AND flight`, `"Peter Soros" AND "black book"`.
- Public reporting used for context only; sources listed in `EVIDENCE-INDEX.md`. Pages that blocked retrieval were not bypassed: The Guardian returned 403; NPR timed out; the Air Mail full article is metered (lede/headline read); the Guardian and Scientific American items are cited from search-result snippets only.

## Sweep counts (snapshot from the 25 Dec 2026 register sweep)

| Entry | Best variant | Corpus docs / pages | Flight-index count |
|---|---:|---:|---:|
| 259 Ratner, Brett | Brett Ratner | 86 / 94 | 3 |
| 74 Chomsky, Noam | Noam Chomsky | 3,931 / 5,671 | 2 |
| 269 Rod-Larsen, Terje | Terje Rod-Larsen | 3,134 / 3,231 | 2 |
| 56 Brockman, John | John Brockman | 2,685 / 3,017 | 2 |
| 57 Bronfman, Edgar | Edgar Bronfman | 81 / 89 | 2 |
| 309 Soros, Peter | Soros, Peter | 7 / 7 | 2 |

## Flight-index profiles (API snapshot, 26 Dec 2026)

- **Ratner:** 3 rows, 2000–2003, all `epsteinexposed` only, tail N908JE: 25 Jul 2000 TEB→PBI; 15 Aug 2000 PBI→TEB (also Lesley Groff); 22 Aug 2003 TEB→LAX; each lists Epstein, Ghislaine Maxwell and Sarah Kellen. No primary manifest or schedule document attached.
- **Chomsky:** 2 rows: 10 Mar 2003 TEB→PBI, N908JE, Epstein/Maxwell/Sarah Kellen/Chomsky (`epsteinexposed` only); 21 Mar 2015 ABQ→PHX "Noam Chomsky and companion (Valeria)" from `scheduling_emails` (`EFTA02083203`), no tail or manifest (email: staff at Zorro Ranch discussing guests returning to Phoenix). A May 2015 JetSuite/JLA charter TEB→BED for the Chomskys (`EFTA02077310`) is not in the flight index.
- **Rod-Larsen:** 2 rows, 6–7 Jul 2012 OSL→CDG→OSL, `eticket_orbitz`, Air France AF1275/AF2074 economy round trip booked through Business Travel Unlimited Vienna ("ROD LARSEN/TERJE MR"); the index treats spelling variants "Terje Rod-Larsen"/"Terje Roed Larsen" as two passengers and the two legs as two rows. No Epstein aircraft.
- **Brockman:** 2 rows: 20 Feb 2002 JFK→MRY, N908JE, 18 passengers incl. Epstein, John Brockman, Daniel Dennett, Steven Pinker, Michael Wolff, Geraldine Laybourne, Nina Zagat and Sarah Kellen (sources `carstensen`/`epsteinexposed`/`primary`; no EFTA manifest document); 17 Mar 2016 NEWYORK*→BED, source `ho_vision` from schedule `HOUSE_OVERSIGHT_002122`; actual JetSuite reservation `EFTA02705024` (RSP661, Citation Jet 3 N782JS, account Jeffrey Epstein, contact Richard Kahn) confirms a round trip KTEB→KBED→KTEB with Epstein, John Brockman, Max Brockman and Nicolas Negroponte.
- **Bronfman:** 2 rows, 10 and 24 Oct 1998, `epsteinexposed` only: TEB→PBI on N908JE ("Edgar Bronfman Sr.", Ghislaine Maxwell, Epstein, Sarah Kellen) and PBI→TEB on N212JE ("Edgar Bronfman Sr.", Epstein). No primary manifest.
- **Soros:** 2 rows, 2000: 28 Jan 2000 TEB→PBI (N212JE/N908JE; sources carstensen/cbp_border/epsteinexposed/primary; only Epstein and "JE" tied to non-epsteinexposed sources; "Peter Soros" epsteinexposed only; cites `EFTA02727130`) and 5 Feb 2000 PBI→TEB (N212JE, Epstein + Peter Soros, `epsteinexposed` only, f-213).

## Public sources consulted

- DOJ Section 3 Report to Congress (14 Feb 2026) text-extracted locally: names list pp. 4–5; caveat p. 3.
- Ratner: Fox News Digital (2 Feb 2026); BBC News (3 Feb 2026; 26 Feb 2026).
- Chomsky: BBC News (8 Feb 2026; 26 Feb 2026); Guardian (3 Feb 2026 and 22 Nov 2025, search snippets only); Scientific American (13 Nov 2025, search snippet only).
- Rod-Larsen: PassBlue (29 Oct 2020); AP (29 Oct 2020); Økokrim (9 Feb 2026); Reuters and BBC News (9 Feb 2026); NewsInEnglish.no (8 Feb 2026); Al Jazeera (12 Feb 2026); Euronews (27 Apr 2026, search snippet only).
- Brockman: BuzzFeed News (2019); The 19th (23 Feb 2026); Air Mail (18 Apr 2026); NPR (9 Mar 2026, search snippet only).
- Bronfman: no substantive Epstein-related reporting located. Peter Soros: NY Magazine "Updated Epstein List" (search snippet); epsteinexposed person page; no substantive allegation located.

## Limits and handling

- Merged flight-index counts are not exhibit-verified. In this batch: Ratner, Bronfman, the 2003 Chomsky row and the Soros rows rely on `epsteinexposed` attributions; Rod-Larsen's two rows are a single commercial round trip; Chomsky's 2015 row comes from scheduling emails; Brockman's 2016 row is a charter on Epstein's account. The index's "2" or "3" cannot be used as flight totals.
- Identity: "Edgar Bronfman" corpus references mix Edgar Bronfman Sr. (Seagram; 1998 flight rows) and Edgar Bronfman Jr. (Warner Music); the Accretive LLC contact/prospect entries do not resolve Sr./Jr.
- No private individuals contacted; no redactions reversed; no filings/referrals; no private contact details or non-public victim/witness identities reproduced; no graphic abuse details.
- Remaining queued: 6 flight-priority entries with one hit each (Wexner 340, Pritzker 255, Kissinger 169, Bloomberg 41, Briatore 55, Fanjul 110) and 43 high-volume entries.
