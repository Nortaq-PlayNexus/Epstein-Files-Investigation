# Search log — register priority flight batch 1 (25 December 2026)

**Subjects:** Bill Clinton (76), Doug Band (19), Alan Dershowitz (91), Ehud Barak (21), Jean Luc Brunel (58), Kevin Spacey (310). Selected from `research/named-persons-register-sweep-2026-12-25/REPORT.md` §4.1 (flight-index priority entries without dedicated/related review).

## APIs and method

- `https://epstein-data.com/api/corpus/count` and `/api/corpus/search?q="NAME"&limit=10` for exact-name counts and top documents.
- `https://epstein-data.com/api/corpus/flights/person/{NAME}` for merged flight-index profiles (count, first/last seen, by_year, top routes, top co-travelers). These counts are merged-index signals, not exhibit-verified totals; for Clinton (72 vs about 26 legs cited in reporting) and Band (68 vs 26–35 cited) they are unreconciled.
- `https://epstein-data.com/api/corpus/document/{ID}/{page}` for selected pages (0-based page index). Pages read: `EFTA00578629` pp. 0–1, `EFTA02796838` pp. 11–13, `EFTA00593820` p. 0, `EFTA00191396` pp. 37–38, `EFTA00579558` p. 0, `EFTA00579088` p. 0, `EFTA00579274` p. 0, `EFTA01762879` p. 0, `EFTA01958045` p. 0.
- Official transcripts downloaded with Python requests + PyMuPDF text extraction (hashes in `EVIDENCE-INDEX.md`): Band interview transcript (`Band-Final-Transcript-7.16.26.pdf`) and Clinton deposition transcript (`WJC-Final-Transcript.pdf`); both public House Oversight PDFs.
- Web searches for public context: `Bill Clinton Epstein flights denial 2025 2026 records`; `Doug Band Epstein emails Ghislaine Maxwell flight logs`; `Alan Dershowitz Giuffre Epstein allegations denied lawsuit outcome`; `Ehud Barak Jeffrey Epstein emails flights relationship`; `Jean-Luc Brunel Epstein charges death 2022 denied`; `Kevin Spacey Jeffrey Epstein Africa trip flight logs 2002`. Search results read for URLs and snippets; selected sources fetched and cited in `EVIDENCE-INDEX.md`.

## Sweep counts copied from the register-wide pass

| Entry | Best variant | Corpus docs / pages | Flight-index count |
|---|---:|---:|---:|
| 76 Clinton, Bill | Bill Clinton | 2,446 / 3,661 | 72 |
| 19 Band, Doug | Doug Band | 240 / 278 | 68 |
| 91 Dershowitz, Alan | Alan Dershowitz | 2,570 / 4,838 | 54 |
| 21 Barak, Ehud | Ehud Barak | 4,251 / 4,639 | 27 |
| 58 Brunel, Jean Luc | Jean Luc Brunel | 5,562 / 6,413 | 22 |
| 310 Spacey, Kevin | Kevin Spacey | 313 / 466 | 21 |

## Flight-index profiles (API snapshot 25 Dec 2026)

- **Clinton:** first 2001-06-15, last 2005-00-00; by_year 2001:5, 2002:45, 2003:18, 2004:2, 2005:2; top routes TEB→PBI 13, PBI→TEB 7, STT→TEB 2; top co-travelers Epstein 65, Band 60, Maxwell 58, Kellen 39.
- **Band:** first 2001-06-15, last 2004-05-06; by_year 2001:5, 2002:41, 2003:20, 2004:2; top routes TEB→PBI 11, PBI→TEB 5, STT→TEB 2; top co-travelers Epstein 62, Maxwell 57, Clinton 57, Kellen 34.
- **Dershowitz:** first 1996-09-08, last 2007-12-14; by_year 1996–2007 (2004 and 2005 highest at 9 each); top routes PBI→TEB 13, TEB→PBI 10, STT→TEB 4, BED→TEB 4, STT→PBI 4; top co-travelers Epstein 46, Maxwell 28, Kellen 22, Visoski 10.
- **Barak:** first 1999-10-02, last 2015-09-16; by_year 1999:3, 2000:1, 2002:3, 2003:2, 2004:4, 2005:2, 2013:3, 2014:8, 2015:1; top routes PBI→TEB 7, TEB→PBI 6; top co-travelers Epstein 17, Maxwell 10, Kellen 9, George Mitchell 2, Nili Priell Barak 2.
- **Brunel:** first 2002-06-21, last 2013-06-07; by_year 2002:3, 2003:3, 2004:1, 2005:4, 2006:1, 2007:1, 2010:4, 2011:1, 2013:4; top routes PBI→TEB 3, TQPF→PBI 2; top co-travelers Epstein 21, `[REDACTED]` 16, “Jean-Luc Brunel” 15, Visoski 9, Kellen 7, Maxwell 5.
- **Spacey:** first 2002-09-21, last 2005-00-00; by_year 2002:19, 2005:2; 2002 routes follow JFK→Azores→Accra→Abuja→Kigali→Maputo→Cape Town→Paris; top co-travelers Chris Tucker 21, Clinton 20, Band 19, Nonacs 18, Casey/Laura Wasserman 17 each, Maxwell 17, Epstein 16.

## Limits and handling

- No private individuals contacted; no FOIA, filing or referral; no redactions reversed; no victim/witness identities or graphic details reproduced.
- Corpus snippets included unadjudicated litigation questions and public-tip emails; these are labelled as such in `REPORT.md` and `EVIDENCE-INDEX.md`.
- The remaining 22 flight-priority entries and the high-volume entries from the register sweep are not covered in this batch.
