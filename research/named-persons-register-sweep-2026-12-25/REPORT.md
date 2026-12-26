# Named Persons Register — register-wide Epstein-record sweep (25 December 2026)
**Repository base:** `main` at `5a01fb922542872f62854db44bb2af93e32f39f8`
**Status:** Register-wide first-pass source screening and coverage ledger. This is not an allegation, a finding of contact or wrongdoing, or a substitute for individual dossier review.
**Companion files:** `REGISTER-SWEEP.csv` (all 349 rows with tested variants, counts and top document references), `SEARCH_LOG.md`; updated list: [`THE-NAMED-PERSONS-REGISTER.md`](../../THE-NAMED-PERSONS-REGISTER.md).

**Follow-up (25 Dec 2026):** Batch 1 individual reviews are completed for six flight-priority entries — Bill Clinton (76), Doug Band (19), Alan Dershowitz (91), Ehud Barak (21), Jean Luc Brunel (58) and Kevin Spacey (310) — in [`research/register-priority-flight-batch1-2026-12-25/REPORT.md`](../register-priority-flight-batch1-2026-12-25/REPORT.md). The table below and `REGISTER-SWEEP.csv` retain the original screening snapshot; the register list links the new batch 1 reviews. **Batch 2 (26 Dec 2026):** individual reviews are also completed for Reid Hoffman (140), Larry Summers (323), Jes Staley (314), Henry Jarecki (155) and Peter Mandelson (190) in [`research/register-priority-flight-batch2-2026-12-26/REPORT.md`](../register-priority-flight-batch2-2026-12-26/REPORT.md). **Batch 3 (26 Dec 2026):** individual reviews are also completed for Cher (73), Jay Lefkowitz (177), John Phelan (239), Bill Richardson (267) and Steve Bannon (20) in [`research/register-priority-flight-batch3-2026-12-26/REPORT.md`](../register-priority-flight-batch3-2026-12-26/REPORT.md). **Batch 4 (26 Dec 2026):** individual reviews are also completed for Brett Ratner (259), Noam Chomsky (74), Terje Rod-Larsen (269), John Brockman (56), Edgar Bronfman (57) and Peter Soros (309) in [`research/register-priority-flight-batch4-2026-12-26/REPORT.md`](../register-priority-flight-batch4-2026-12-26/REPORT.md). **Batch 5 (26 Dec 2026):** individual reviews are also completed for Les Wexner (340), Thomas Pritzker (255), Henry Kissinger (169), Michael Bloomberg (41), Flavio Briatore (55) and Pepe Fanjul (110) in [`research/register-priority-flight-batch5-2026-12-26/REPORT.md`](../register-priority-flight-batch5-2026-12-26/REPORT.md). Variant re-checking raised the flight-index counts for Wexner (from 1 to 16 under "Leslie Wexner"/"Wexner") and Pritzker (from 1 to 3 under "Tom Pritzker"); the table below retains the original snapshot. All 28 original flight-priority entries now have individual reviews. **Batch 6 (26 Dec 2026):** individual reviews are also completed for the first six high-volume entries from §4.2 - Michael Wolff (343), Peter Thiel (328), Daniel Siad (305), Elon Musk (216), Barack Obama (224) and David Boies (43) - in [`research/register-priority-flight-batch6-2026-12-26/REPORT.md`](../register-priority-flight-batch6-2026-12-26/REPORT.md). All six returned 0 exact-name flight-index rows; surname-only checks for "Siad" and "Musk" produced only false positives (a substring collision with another passenger's surname and travel arranged by Kimbal Musk's travel office, respectively). The table below retains the original snapshot. Several of these merged counts rest on third-party index attributions or non-manifest records; the table below retains the original snapshot. The batch 3 review found that the 25 flight-index rows returned for Cher are substring matches to other passengers' names, not records naming the singer; the table below retains the original snapshot.
## 1. What was done
All **349 entries** in `THE-NAMED-PERSONS-REGISTER.csv` were screened on 25 December 2026 against the epstein-data full-text corpus API and flight-index person endpoint, using the supplied name and up to three normalized variants (for example, `Clinton, Bill` / `Bill Clinton`; pair entries queried as both individuals). Existing dedicated and related research in this repository was mapped and linked. The main register now carries a fourth column, **Repo review (25 Dec 2026)**, recording the outcome for every name; the underlying counts, variants and top document references are in `REGISTER-SWEEP.csv`.
**This round is a register-wide coverage and screening pass, not 349 completed dossiers.** Entries with no dedicated review and direct index signals are flagged below for individual dossier work; entries with no exact-name hits are recorded as screened and remain open to variant/name-collision checks. No private individuals were contacted; no redactions were reversed; no non-public records were used.
## 2. Coverage summary
- Total register entries: **349** (302 `Reg.`; 47 `Black book`).
- Existing **dedicated** research/dossier: **14** entries; **related/partial** coverage: **8** entries.
- No dedicated/related review yet: **327** entries. Of these, **315** returned at least one exact-name corpus hit or flight-index hit; **12** returned no exact-name corpus hits and no flight-index hits across tested variants.
- Among the 327 without dedicated/related review: **28** have flight-index hits (priority review), **43** have ≥200 exact-name corpus documents (high-volume review), and **244** have 1–199 corpus documents.
**Reading the counts.** Counts are exact-phrase hits in the epstein-data full-text index (1.4M+ documents), not verified associations. Common names, namesakes, news clippings, quotations about third parties and OCR variants can inflate counts. A hit is a lead to inspect, not evidence of contact, knowledge or wrongdoing; a zero count is not proof of no connection. The flight-index endpoint is a merged index and prior review of the Trump entry showed rows not supported by the primary exhibit, so flight counts require exhibit-level verification.
## 3. Existing dedicated and related reviews
| No. | Register entry | Review | Path |
|---:|---|---|---|
| 1 | Acosta, Alexander | dedicated — Acosta dossier | [SUPPLEMENTARY/People/A/Acosta, Alexander/ALEXANDER_ACOSTA_DOSSIER.md](../../SUPPLEMENTARY/People/A/Acosta%2C%20Alexander/ALEXANDER_ACOSTA_DOSSIER.md) |
| 9 | Althorpe, Charlie | dedicated — Charles Spencer / Althorp report | [research/charles-spencer-althorp-2026-12-19/REPORT.md](../../research/charles-spencer-althorp-2026-12-19/REPORT.md) |
| 10 | Andrew Mountbatten-Windsor | dedicated — Andrew master investigation | [SUPPLEMENTARY/People/A/Andrew Mountbatten-Windsor/MASTER-INVESTIGATION-ANDREW-MOUNTBATTEN-WINDSOR.md](../../SUPPLEMENTARY/People/A/Andrew%20Mountbatten-Windsor/MASTER-INVESTIGATION-ANDREW-MOUNTBATTEN-WINDSOR.md) |
| 26 | Beyonce | dedicated — Beyonce report | [research/beyonce-doj-section3-trace-2026-12-21/REPORT.md](../../research/beyonce-doj-section3-trace-2026-12-21/REPORT.md) |
| 88 | Cosby, Bill | dedicated — Cosby dossier/addenda | [SUPPLEMENTARY/People/C/Cosby, Bill/EPSTEIN-RELATIONSHIP-AND-DOJ-RECORDS-ADDENDUM.md](../../SUPPLEMENTARY/People/C/Cosby%2C%20Bill/EPSTEIN-RELATIONSHIP-AND-DOJ-RECORDS-ADDENDUM.md) |
| 106 | Epstein, Jeffrey | dedicated — Epstein central-subject index/addenda | [SUPPLEMENTARY/People/E/Epstein, Jeffrey/README.md](../../SUPPLEMENTARY/People/E/Epstein%2C%20Jeffrey/README.md) |
| 112 | Ferguson, Sarah | dedicated — Ferguson report | [SUPPLEMENTARY/Investigations/Sarah-Ferguson-BC502448-PR-Media-Reconstruction-2026-12-19.md](../../SUPPLEMENTARY/Investigations/Sarah-Ferguson-BC502448-PR-Media-Reconstruction-2026-12-19.md) |
| 120 | Gates, Bill | dedicated — Gates report | [SUPPLEMENTARY/Investigations/Bill-Gates-Birdseye-Audit-and-Overlooked-Leads-2026-12-19.md](../../SUPPLEMENTARY/Investigations/Bill-Gates-Birdseye-Audit-and-Overlooked-Leads-2026-12-19.md) |
| 196 | Maxwell, Ghislaine | dedicated — Maxwell index/addendum | [SUPPLEMENTARY/People/M/Maxwell, Ghislaine/README.md](../../SUPPLEMENTARY/People/M/Maxwell%2C%20Ghislaine/README.md) |
| 223 | O'Donnell, Rosie | dedicated — O'Donnell report | [research/rosie-odonnell-epstein-2026-12-25/REPORT.md](../../research/rosie-odonnell-epstein-2026-12-25/REPORT.md) |
| 232 | Patel, Kash | dedicated — Patel report | [SUPPLEMENTARY/Investigations/Kash-Patel-Post-Enactment-Primary-Records-Audit-2026-12-19.md](../../SUPPLEMENTARY/Investigations/Kash-Patel-Post-Enactment-Primary-Records-Audit-2026-12-19.md) |
| 330 | Trump, Donald | dedicated — Trump report | [research/trump-epstein-2026-12-25/REPORT.md](../../research/trump-epstein-2026-12-25/REPORT.md) |
| 334 | Tucker, Chris | dedicated — Tucker report | [SUPPLEMENTARY/Investigations/Chris-Tucker-Epstein-Documentary-Audit.md](../../SUPPLEMENTARY/Investigations/Chris-Tucker-Epstein-Documentary-Audit.md) |
| 335 | Vance, JD | dedicated — Vance report | [SUPPLEMENTARY/Investigations/JD-Vance-Epstein-Audit-2026-12-19.md](../../SUPPLEMENTARY/Investigations/JD-Vance-Epstein-Audit-2026-12-19.md) |
| 7 | Allen, Woody | related — Woody Allen commentary addendum | [SUPPLEMENTARY/People/A/Allen, Woody/BILL-COSBY-COMMENTARY-ADDENDUM.md](../../SUPPLEMENTARY/People/A/Allen%2C%20Woody/BILL-COSBY-COMMENTARY-ADDENDUM.md) |
| 37 | Black, Leon | related — Leon Black comparator | [SUPPLEMENTARY/People/Leon Black/ESTATE-PLANNING-FIRE-DRILL-COMPARATOR-2016.md](../../SUPPLEMENTARY/People/Leon%20Black/ESTATE-PLANNING-FIRE-DRILL-COMPARATOR-2016.md) |
| 121 | Gates, Melinda | related — Melinda Gates in Bill Gates reports | [SUPPLEMENTARY/Investigations/Bill-Gates-Birdseye-Audit-and-Overlooked-Leads-2026-12-19.md](../../SUPPLEMENTARY/Investigations/Bill-Gates-Birdseye-Audit-and-Overlooked-Leads-2026-12-19.md) |
| 280 | Rothschild, Evelyn de | related — Rothschild name-dispute addendum | [SUPPLEMENTARY/People/Evelyn de Rothschild/ROTHSCHILD-FAMILY-NAME-DISPUTE-2015.md](../../SUPPLEMENTARY/People/Evelyn%20de%20Rothschild/ROTHSCHILD-FAMILY-NAME-DISPUTE-2015.md) |
| 285 | Ruemmler, Kathy | related — Ruemmler estate-planning lead | [SUPPLEMENTARY/People/Kathryn Ruemmler/ESTATE-PLANNING-FIRE-DRILL-LEAD-2016.md](../../SUPPLEMENTARY/People/Kathryn%20Ruemmler/ESTATE-PLANNING-FIRE-DRILL-LEAD-2016.md) |
| 331 | Trump, Ivanka | related — Trump family context in Trump report | [research/trump-epstein-2026-12-25/REPORT.md](../../research/trump-epstein-2026-12-25/REPORT.md) |
| 332 | Trump, Melania | related — Trump family context in Trump report | [research/trump-epstein-2026-12-25/REPORT.md](../../research/trump-epstein-2026-12-25/REPORT.md) |
| 333 | Trump, Robert | related — Trump family context in Trump report | [research/trump-epstein-2026-12-25/REPORT.md](../../research/trump-epstein-2026-12-25/REPORT.md) |

## 4. Priority follow-up without a dedicated dossier
### 4.1 Flight-index hits
| No. | Entry | Corpus docs | Flight-index count | Top document references |
|---:|---|---:|---:|---|
| 76 | Clinton, Bill | 2,446 | 72 | EFTA00151188 p.0; EFTA00277086 p.0; EFTA02726484 p.26; EFTA00089385 p.0; EFTA01250251 p.0 |
| 19 | Band, Doug | 240 | 68 | EFTA00579558 p.0; EFTA02333369 p.0; EFTA01137794 p.86; EFTA01137794 p.85; EFTA00615583 p.85 |
| 91 | Dershowitz, Alan | 2,570 | 54 | EFTA00593820 p.0; EFTA01155946 p.0; HOUSE_OVERSIGHT_020662 p.0; EFTA00794015 p.0; EFTA00191396 p.38 |
| 21 | Barak, Ehud | 4,251 | 27 | EFTA01617973 p.2; EFTA00681298 p.0; EFTA01617973 p.0; EFTA02502764 p.0; EFTA02231210 p.0 |
| 73 | Cher | 265 | 25 | EFTA01241865 p.0; EFTA02276090 p.0; EFTA01257487 p.0; EFTA01203419 p.0; EFTA00643110 p.0 |
| 58 | Brunel, Jean Luc | 5,562 | 22 | EFTA01762879 p.0; EFTA01764676 p.0; EFTA00639735 p.0; EFTA01958045 p.0; EFTA01976367 p.0 |
| 310 | Spacey, Kevin | 313 | 21 | EFTA00578629 p.1; EFTA02796838 p.13; EFTA02796838 p.12; EFTA02792145 p.110; EFTA00153942 p.21 |
| 140 | Hoffman, Reid | 2,772 | 17 | EFTA01217873 p.4; EFTA01217873 p.5; EFTA01938769 p.0; EFTA00981884 p.0; EFTA02054619 p.0 |
| 323 | Summers, Larry | 6,076 | 11 | EFTA00517328 p.5; EFTA00517294 p.7; EFTA00517294 p.2; EFTA00517598 p.13; EFTA00518233 p.2 |
| 314 | Staley, Jes | 8,158 | 8 | EFTA01300157 p.0; EFTA00750096 p.0; EFTA01300164 p.0; EFTA00775733 p.0; EFTA02817816 p.1 |
| 155 | Jarecki, Henry | 695 | 7 | EFTA01811894 p.0; EFTA02409104 p.0; EFTA00733161 p.0; EFTA00890530 p.0; EFTA02425616 p.0 |
| 190 | Mandelson, Peter | 5,731 | 6 | EFTA01863065 p.0; EFTA00911560 p.0; EFTA02034032 p.0; EFTA01857162 p.0; EFTA00672420 p.0 |
| 177 | Lefkowitz, Jay | 1,447 | 6 | EFTA00191148 p.41; EFTA00191148 p.43; EFTA00191148 p.40; EFTA00191148 p.44; EFTA00780192 p.0 |
| 267 | Richardson, Bill | 955 | 6 | EFTA02043130 p.1; EFTA00435813 p.0; EFTA02043210 p.0; EFTA00708292 p.0; EFTA01870100 p.0 |
| 239 | Phelan, John | 4 | 4 | EFTA00300965 p.0; HOUSE_OVERSIGHT_005703 p.0; HOUSE_OVERSIGHT_007243 p.0; HOUSE_OVERSIGHT_007357 p.0; EFTA00300965 p.3 |
| 20 | Bannon, Steve | 2,150 | 3 | EFTA01615295 p.1; EFTA01616110 p.0; EFTA01615518 p.0; EFTA01615147 p.5; EFTA00904572 p.0 |
| 259 | Ratner, Brett | 86 | 3 | EFTA01830415 p.0; EFTA00510191 p.5; EFTA01017691 p.0; EFTA02180687 p.0; EFTA00425187 p.0 |
| 74 | Chomsky, Noam | 3,931 | 2 | EFTA00865747 p.0; EFTA01028216 p.0; EFTA01028242 p.0; EFTA02484114 p.0; EFTA00714274 p.0 |
| 269 | Rod-Larsen, Terje | 3,134 | 2 | EFTA00873899 p.0; EFTA00902531 p.0; EFTA01809449 p.0; EFTA01809555 p.0; EFTA00690095 p.0 |
| 56 | Brockman, John | 2,685 | 2 | EFTA02711233 p.0; EFTA00577420 p.1; EFTA01768623 p.0; EFTA00577420 p.3; EFTA02055798 p.0 |
| 57 | Bronfman, Edgar | 81 | 2 | EFTA01376017 p.0; EFTA02593883 p.0; EFTA01463581 p.11; HOUSE_OVERSIGHT_015292 p.0; EFTA02066314 p.2 |
| 309 | Soros, Peter | 7 | 2 | EFTA02846578 p.50; DOJ-OGR-00022291 p.50; EFTA00191467 p.75; EFTA02779392 p.7; HOUSE_OVERSIGHT_014182 p.0 |
| 340 | Wexner, Les | 444 | 1 | EFTA02846578 p.80; DOJ-OGR-00022291 p.80; EFTA00183004 p.22; EFTA00026723 p.0; EFTA02817677 p.2 |
| 255 | Pritzker, Thomas | 210 | 1 | EFTA00580095 p.0; EFTA00580850 p.0; EFTA00580797 p.0; EFTA00582452 p.0; EFTA00581866 p.0 |
| 169 | Kissinger, Henry | 188 | 1 | EFTA01090973 p.364; HOUSE_OVERSIGHT_017446 p.0; HOUSE_OVERSIGHT_026795 p.0; EFTA01171045 p.20; EFTA01171045 p.0 |
| 41 | Bloomberg, Michael | 132 | 1 | EFTA01425460 p.7; EFTA01427203 p.4; EFTA01425498 p.2; EFTA01423242 p.5; EFTA01416062 p.1 |
| 110 | Fanjul, Pepe | 69 | 1 | EFTA02422232 p.0; EFTA01825228 p.0; EFTA00889815 p.0; EFTA00746089 p.0; EFTA00763227 p.0 |
| 55 | Briatore, Flavio | 31 | 1 | EFTA00755881 p.0; EFTA02422133 p.0; EFTA02413612 p.0; EFTA02437186 p.0; EFTA01905650 p.0 |

### 4.2 High-volume exact-name hits (≥200 corpus documents, no flight-index hit)
| No. | Entry | Corpus docs | Top document references |
|---:|---|---:|---|
| 343 | Wolff, Michael | 5,676 | EFTA02578927 p.0; EFTA02342987 p.0; EFTA00831573 p.0; EFTA00826976 p.0; EFTA00633459 p.0 |
| 328 | Thiel, Peter | 2,407 | EFTA00456651 p.0; EFTA00862597 p.0; EFTA02466647 p.0; EFTA00853853 p.0; EFTA00946284 p.0 |
| 305 | Siad, Daniel | 1,880 | EFTA01214945 p.15; EFTA01217959 p.1; EFTA01217959 p.2; EFTA01210653 p.13; EFTA01218458 p.9 |
| 216 | Musk, Elon | 1,215 | EFTA02624846 p.0; EFTA00632426 p.0; EFTA00955438 p.0; EFTA01024059 p.0; EFTA02146272 p.0 |
| 224 | Obama, Barack | 1,106 | EFTA00680235 p.1; EFTA01142223 p.1; EFTA01746762 p.0; EFTA01959021 p.4; EFTA02614142 p.0 |
| 43 | Boies, David | 1,097 | EFTA00596325 p.19; EFTA00806813 p.4; EFTA00806813 p.5; EFTA02819831 p.1; EFTA00092647 p.9 |
| 78 | Clinton, Hillary | 1,061 | EFTA01041250 p.1; HOUSE_OVERSIGHT_026627 p.0; HOUSE_OVERSIGHT_026629 p.0; HOUSE_OVERSIGHT_026628 p.0; EFTA02446397 p.0 |
| 14 | Audrey, Strauss | 887 | EFTA00087102 p.0; EFTA00019082 p.1; EFTA00093507 p.1; EFTA00094592 p.1; EFTA00018544 p.0 |
| 208 | Moe, Alison | 833 | EFTA02843065 p.104; DOJ-OGR-00019237 p.104; EFTA02825196 p.54; EFTA02844110 p.8; DOJ-OGR-00001318 p.54 |
| 53 | Branson, Richard | 757 | EFTA02049288 p.0; EFTA00392474 p.0; EFTA02142858 p.0; EFTA02049567 p.1; EFTA00392476 p.0 |
| 336 | Villafana, Marie | 747 | EFTA00191148 p.41; EFTA00209306 p.6; EFTA01081270 p.4; EFTA00191199 p.55; EFTA00191199 p.56 |
| 47 | Bono | 739 | EFTA01201650 p.5; EFTA01088809 p.1; EFTA01088809 p.0; EFTA02758734 p.12; EFTA01130642 p.11 |
| 62 | Bush Jr., George | 707 | EFTA01142223 p.1; EFTA00042963 p.151; EFTA00637225 p.2; EFTA00677583 p.3; EFTA00162594 p.0 |
| 63 | Bush, George W. | 707 | EFTA01142223 p.1; EFTA00042963 p.151; EFTA00637225 p.2; EFTA00677583 p.3; EFTA00162594 p.0 |
| 243 | Pomerantz, Lara | 706 | EFTA02843065 p.44; EFTA02824716 p.65; EFTA02843520 p.45; EFTA02843520 p.129; DOJ-OGR-00019237 p.44 |
| 271 | Rohrbach, Andrew | 627 | EFTA02844213 p.1396; DOJ-OGR-00020385 p.1396; EFTA02836763 p.36; EFTA02838105 p.23; EFTA02838256 p.28 |
| 197 | Maxwell, Robert | 599 | EFTA01229096 p.0; EFTA02822837 p.22; EFTA02816120 p.3; EFTA01246381 p.1; EFTA01582853 p.0 |
| 220 | Netanyahu, Benjamin | 536 | EFTA01615636 p.5; EFTA01652143 p.6; EFTA01652337 p.5; EFTA01652016 p.18; EFTA00665489 p.1 |
| 87 | Copperfield, David | 504 | HOUSE_OVERSIGHT_003929 p.0; EFTA00350791 p.0; EFTA00335942 p.0; EFTA02082831 p.0; EFTA00335946 p.1 |
| 263 | Reiter, Michael | 494 | EFTA02429105 p.0; EFTA02428927 p.0; HOUSE_OVERSIGHT_010500 p.0; HOUSE_OVERSIGHT_008988 p.0; EFTA00762997 p.0 |
| 31 | Biden, Joe | 450 | EFTA00046963 p.413; EFTA01652825 p.3; EFTA00046963 p.453; EFTA00160591 p.42; EFTA01212921 p.4 |
| 167 | Kerry, John | 439 | EFTA01929380 p.1; EFTA00987281 p.0; EFTA00183004 p.15; EFTA01092485 p.1; EFTA02214148 p.8 |
| 6 | Allen, Paul | 429 | EFTA01929926 p.0; EFTA02110031 p.0; EFTA02110718 p.0; EFTA02111087 p.0; EFTA02111710 p.0 |
| 24 | Belohlavek, Lanna | 425 | EFTA00227071 p.151; EFTA00227071 p.150; EFTA00214997 p.0; EFTA00227225 p.151; EFTA00215000 p.0 |
| 261 | Reagan, Ronald | 410 | EFTA02039950 p.0; EFTA00843263 p.6; EFTA02121177 p.0; EFTA00843351 p.6; EFTA00378569 p.1 |
| 283 | Rowan, Marc | 394 | EFTA00833959 p.0; EFTA02122940 p.0; EFTA00833961 p.0; EFTA00333099 p.0; EFTA00644430 p.0 |
| 322 | Sultan Ahmed bin Sulayem | 378 | EFTA01618624 p.0; EFTA01618624 p.1; EFTA02570646 p.0; EFTA02344820 p.0; EFTA01988745 p.0 |
| 272 | Romney, Mitt | 351 | EFTA01146575 p.0; EFTA00160570 p.13; EFTA00025443 p.0; EFTA01146575 p.1; EFTA01091810 p.0 |
| 316 | Starr, Kenneth | 334 | EFTA01015465 p.0; EFTA00557647 p.1; EFTA02786778 p.9; EFTA02530394 p.0; EFTA00210110 p.3 |
| 349 | Zuckerberg, Mark | 331 | EFTA01034155 p.0; EFTA02459739 p.0; EFTA00651835 p.1; EFTA00696098 p.1; EFTA01034155 p.1 |
| 38 | Blair, Tony | 327 | EFTA00681800 p.0; EFTA00144276 p.25; EFTA00988135 p.0; EFTA00144597 p.120; EFTA00741577 p.0 |
| 342 | Williams, Damian | 322 | EFTA01682006 p.0; EFTA00028257 p.1; EFTA00098997 p.2; EFTA00094633 p.1; EFTA00025287 p.4 |
| 65 | Bush, President (G.H.W.) | 257 | EFTA00365521 p.1; EFTA00365617 p.1; EFTA02056890 p.1; EFTA00468977 p.1; EFTA01208885 p.9 |
| 8 | Allred, Gloria | 254 | EFTA01649798 p.1; EFTA00151476 p.1; EFTA00153003 p.2; EFTA00152800 p.1; EFTA00153003 p.1 |
| 153 | Jackson, Michael | 240 | EFTA01194634 p.26; EFTA02140466 p.0; EFTA00165133 p.1; EFTA02145454 p.0; EFTA02145509 p.0 |
| 200 | McCain, John | 236 | EFTA00853935 p.38; EFTA00985576 p.0; HOUSE_OVERSIGHT_020816 p.0; HOUSE_OVERSIGHT_021107 p.0; EFTA01115643 p.0 |
| 22 | Barr, William | 233 | EFTA00044963 p.78; EFTA00056410 p.957; EFTA00044963 p.83; HOUSE_OVERSIGHT_033349 p.0; EFTA00028279 p.0 |
| 25 | Berman, Geoffrey | 227 | EFTA00099264 p.1; EFTA00068085 p.1; EFTA00068037 p.1; EFTA00080475 p.0; EFTA00078452 p.1 |
| 27 | Bezos, Jeff | 227 | EFTA02473206 p.0; EFTA01245597 p.4; EFTA02657514 p.0; EFTA01217585 p.0; HOUSE_OVERSIGHT_033571 p.0 |
| 240 | Plaskett, Stacey | 225 | EFTA00364326 p.0; EFTA02099269 p.0; EFTA00664943 p.0; EFTA00450446 p.0; EFTA01806015 p.0 |
| 174 | Kushner, Jared | 219 | HOUSE_OVERSIGHT_033304 p.0; EFTA02631534 p.0; EFTA01612230 p.11; EFTA00394771 p.2; HOUSE_OVERSIGHT_028810 p.0 |
| 290 | Scarola, John | 211 | EFTA00809145 p.1; EFTA01032598 p.3; EFTA00808590 p.16; EFTA00597471 p.4; EFTA00080578 p.2 |
| 306 | Snowden, Edward | 200 | HOUSE_OVERSIGHT_020424 p.0; EFTA01970756 p.0; HOUSE_OVERSIGHT_019809 p.0; HOUSE_OVERSIGHT_019798 p.0; HOUSE_OVERSIGHT_019797 p.0 |

Counts and references in these tables are index signals only. Document/page references use the API result identifiers; verify page numbering against the underlying PDF (the API `page_number` is a 0-based index). Before any narrative statement about a person, inspect the cited pages and distinguish the named person from namesakes, third-party mentions and OCR noise.
## 5. Entries with no exact-name hits in tested variants
The following **12** entries had 0 corpus documents and 0 flight-index hits across tested variants. Zero hits do not exclude unindexed, misspelled, OCR-corrupted or nickname references.
33. Bismarck, Debbie von, 107. Erben, Germann, 109. Fairweather, Catherine, 129. Hanover, Ernst, 135. Hawk, Rony, 137. Heseltine, Michael, 199. McAlpine, Lord Alistair, 205. Milikowski, Nathan, 228. Oppenheim, Laurie, 279. Rothschild, Edward de, 291. Schenberg, Janis, 318. Stordalen, Gunhild
**Surname/broader-variant follow-up for those 12 entries:** `von Bismarck` = 18 docs (33); `Erben` = 6 (107); `Fairweather` = 14 (109); `Heseltine` = 27 (137); `Lord McAlpine` = 4 / `McAlpine` = 21 (199); `Stordalen` = 3 (318). Surname-only searches for Hawk (610 docs/3 flight rows), Oppenheim (581/4), Rothschild (11,996/2) and Hanover are too broad or noisy for identity attribution; `Milikowski` and `Schenberg` returned 0. All remain identity-unresolved and are recorded in `REGISTER-SWEEP.csv` notes; none is treated as a connection.
## 6. Limits and next steps
- **Names and labels are unchanged** in the supplied register; the new fourth column is repository-added review metadata. Source CSV remains unchanged.
- **Do not upgrade a hit to a finding.** This pass did not interview anyone, did not contact private individuals, and did not reverse redactions. It read API counts/search metadata only; it did not reproduce victim/witness identities or graphic details.
- **Next:** open individual dossier work for the flight-hit and high-volume entries in §4, starting with the highest-signal names; for each, inspect the cited documents and any broader public record, and update the register row from “Screened” to a linked dossier when complete.
- **Method/reproducibility:** exact API endpoints, variants and caveats are in `SEARCH_LOG.md`; full per-entry details are in `REGISTER-SWEEP.csv`.
