# Search Log — Rosie O'Donnell / Epstein records audit

**Date of searches:** 25 December 2026 (UTC)  
**Primary full-text index:** `https://epstein-data.com/api/corpus` — self-described as 1,416,831 documents / 2,915,593 pages; read-only, no API key. Counts from `/count`; results from `/search`; page text from `/document`; flight index from `/api/corpus/flights/person/...` (15,264 flights, 1991-04-25 to 2020-11-12).  
**Secondary discovery index:** `https://api.epsteingraph.com` — ~1.2m documents; person page `rosie-o-donnell`; used for discovery only. Automatic entity matching produced false positives.

---

## 1. Exact-name counts (epstein-data index)

**Tokenizer caveat:** the straight-apostrophe query `"Rosie O'Donnell"` returns **0** documents in the epstein-data index (apostrophe splits tokens). The spaced/curly/backtick forms each return the real set of **29 documents / 29 pages**. All 29 were reviewed individually.

| Query | Matching docs | Matching pages |
|---|---:|---:|
| `"Rosie O Donnell"` | 29 | 29 |
| `"Rosie O’Donnell"` (curly apostrophe) | 29 | 29 |
| ``"Rosie O`Donnell"`` | 29 | 29 |
| `"Rosie O'Donnell"` (straight apostrophe) | 0 | 0 (tokenizer artifact) |
| `"Rosie O Donnel"` / `"Rosie ODonnel"` / `"Rosie ODonell"` / `"Rosie O Donel"` / `"Rose O Donnell"` / `"Rosie O’Donnel"` | 0 each | 0 |
| `"Rosie"` | 187 | 353 |
| `"Rosie" AND Epstein` | 44 | 46 |
| `"Rosie O Donnell" AND Epstein` | 8 | 8 |
| `"Rosie O’Donnell" AND Epstein` | 8 | 8 |
| `"Rosie O Donnell" AND Trump` | 9 | 9 |
| `"Rosie" AND Trump` | 12 | 13 |
| `"O'Donnell"` | 13 | 23 |
| `"ODonnell"` | 13 | 23 |
| `"Rosie O Donnell" AND "Kelli"` | 0 | 0 |
| `"Rosie O Donnell" AND "The View"` | 2 | 2 |
| `"Rosie O Donnell" AND "Ellen DeGeneres"` | 2 | 2 |
| `"Rosie O Donnell" AND "Whoopi Goldberg"` | 1 | 1 |
| `"Rosie O Donnell" AND "Joy Behar"` | 1 | 1 |
| `"Rosie O Donnell" AND "Megyn Kelly"` | 8 | 8 |
| `"Rosie O Donnell" AND "Arianna Huffington"` | 3 | 3 |
| `"Rosie O Donnell" AND "Bette Midler"` | 2 | 2 |
| `"Rosie O Donnell" AND "Lisa Bloom"` | 2 | 2 |
| `"Rosie O Donnell" AND "flight"` | 1 | 1 |
| `"Rosie O Donnell" AND "jet"` | 1 | 1 |
| `"Rosie O Donnell" AND "island"` | 3 | 3 |
| `"Rosie O Donnell" AND "Black Book"` | 0 | 0 |
| `"Rosie O Donnell" AND "contact book"` | 0 | 0 |
| `"Rosie O Donnell" AND "address book"` | 0 | 0 |
| `"Rosie O Donnell" AND "donation"` | 1 | 1 |
| `"Rosie O Donnell" AND "donor"` | 1 | 1 |
| `"Rosie O Donnell" AND "foundation"` | 6 | 6 |
| `"Rosie O Donnell" AND "gala"` | 6 | 6 |
| `"Rosie O Donnell" AND "benefit"` | 3 | 3 |
| `"Broadway Kids"` | 7 | 7 |
| `"Broadway Kids Foundation"` | 3 | 3 |
| `"rosiesbroadwaykids.org"` | 3 | 3 |
| `"Rosie’s Broadway Kids"` / `"Rosie's Broadway Kids"` | 0 | 0 |
| `"Rosie's Broadway"` / `"Rosie's Kids"` | 0 | 0 |
| `"Kelli Carpenter"` | 0 | 0 |
| `"Michelle Rounds"` | 0 | 0 |

### Orbit / related-name counts

| Query | Docs / pages | With Epstein |
|---|---:|---:|
| `"Donald Trump"` + `"Rosie O Donnell"` | 9 / 9 | — |
| `"Ellen DeGeneres"` | 27 / 29 | 6 / 7 |
| `"Whoopi Goldberg"` | 26 / 26 | 4 / 4 |
| `"Barbara Walters"` | 71 / 80 | 27 / 30 |
| `"Star Jones"` | 5 / 5 | 5 / 5 |
| `"Meredith Vieira"` | 19 / 19 | 8 / 8 |
| `"Joy Behar"` | 6 / 6 | 0 / 0 |
| `"Megyn Kelly"` | 24 / 26 | 4 / 4 |
| `"Arianna Huffington"` | 119 / 126 | 33 / 33 |
| `"Bette Midler"` | 58 / 60 | 32 / 32 |
| `"Lisa Bloom"` | 89 / 130 | 78 / 113 |
| `"Olivia Newton-John"` | 12 / 12 | 6 / 6 |
| `"Gruner + Jahr"` | 5 / 7 | 2 / 3 |
| `"Rosie magazine"` | 1 / 1 | 1 / 1 |

These are document-level index counts; co-occurrence with Epstein is not evidence of contact or relationship.

---

## 2. Flight-index checks

| Name queried | Flight count |
|---|---:|
| `Rosie O Donnell` | 0 |
| `Rosie ODonnell` | 0 |
| `Rosie` | 0 |
| `O Donnell` | 0 |

Epstein Graph person page `rosie-o-donnell` also reports `flight_log_count: 0`. No flight-log or island-visit support exists in these indexes.

---

## 3. Epstein Graph cross-check

- Person page `rosie-o-donnell`: **13 documents / 10 mentions / 8 emails / 0 flight logs / 97 connection edges** (document co-mentions). Document types: 8 email, 2 news clipping, 1 legal filing, 1 other, 1 photograph. Data sources: epstein_transparency_act 9, oversight_11122025 3, cv-07433 1.
- Top "connections" (co-mention only, not relationships): Ellen DeGeneres 3, Jeffrey Epstein 3, Bill Clinton 3, Terry Kafka 3, Barack Obama 3, Hillary Clinton 3, Bernie Sanders 3, Al Gore 3, Colin Firth 3, Ted Kennedy 3, Janet Kafka 3, Donald Trump 2, Bill Gates 2, Tina Brown 2, etc. These reflect document-level media/satire co-mentions (e.g., satirical "shortest books" list, Katie Johnson article), **not a social network**.
- Epstein Graph document search for `Rosie O'Donnell`: **28 results**; 20 are genuine O'Donnell docs included in the 29 above; **8 are false positives**: `BLACKBOOK`, `CASE18286811` (match `O'Donnell, Mr Carletta`), and six FBI Public Affairs news briefings mentioning **Norah O'Donnell** (EFTA01658070, EFTA00150380, EFTA00136157, EFTA00137248, EFTA00149162, EFTA01658816).

---

## 4. Document-set reconciliation (29 exact docs)

| Category | Count | Docs |
|---|---:|---|
| Politics / Trump / Katie Johnson | 8 | EFTA00699314, EFTA00699322, EFTA00832161, HOUSE_OVERSIGHT_025915, HOUSE_OVERSIGHT_025922, HOUSE_OVERSIGHT_025930, EFTA01433755, EFTA01386394 |
| Charity event calendars/galas | 5 | EFTA02420041, EFTA02420330, HOUSE_OVERSIGHT_018078, EFTA01790842, EFTA01865655 |
| Media / satire / newsletters / sidebars | 16 | EFTA01959021, HOUSE_OVERSIGHT_026518, EFTA02334699, EFTA02786756, EFTA01116468, EFTA00356441, EFTA01743009, EFTA01743035, EFTA00811276, HOUSE_OVERSIGHT_015268, HOUSE_OVERSIGHT_015032, EFTA00259779, EFTA00605732, EFTA02754729, EFTA00191264, EFTA01193973 |
| **Total** | **29** | |

`"Rosie O Donnell" AND Epstein` = 8 docs: EFTA01433755, EFTA00605732, EFTA02754729, EFTA00191264, EFTA01116468, EFTA00259779, EFTA01193973, EFTA01386394. All are incidental co-occurrences (separate news items/sidebars or separate clips within one compilation).

---

## 5. How results were reviewed

1. Counted straight/curly/spaced/typo variants on epstein-data; discovered the straight-apostrophe tokenizer quirk and fixed the search set to the 29 docs returned by `"Rosie O Donnell"` / `"Rosie O’Donnell"`.
2. Fetched page text for all 29 exact-name documents (via Epstein Graph raw text and epstein-data pages), extracted context around "Rosie"/"O'Donnell", and classified each document by context and date.
3. Scanned every `"Rosie"`/`"O'Donnell"` hit in the wider set to identify other Rosies/O'Donnells and false positives.
4. Checked the released **Black Book/contact directory** (`BLACKBOOK`, `CASE18286811`) text: zero "Rosie", only `O'Donnell, Mr Carletta`.
5. Downloaded official DOJ PDFs for representative documents (23 DOJ PDFs, 1 mirror PDF for EFTA02786756, plus DOJ Section 3 report), verified hashes and page counts; see `SOURCE_HASHES.csv`.
6. Checked flight index and Epstein Graph; cross-checked public reporting (DOJ report, Newsweek 2023, Time 2025, Variety/Wrap/Deadline 2026, CNN/Fox/WION/WTPN coverage of the 2026 list).

---

## 6. Reproducible queries

```bash
# The working exact-name query (spaced/curly; straight apostrophe returns 0)
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Rosie%20O%20Donnell%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Rosie%20O%20Donnell%22%20AND%20Epstein'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Rosie%20O%20Donnell%22%20AND%20%22Black%20Book%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Kelli%20Carpenter%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Broadway%20Kids%20Foundation%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Rosie%22%20AND%20Epstein'
curl -s 'https://epstein-data.com/api/corpus/flights/person/Rosie%20O%20Donnell'
curl -s 'https://api.epsteingraph.com/api/people/rosie-o-donnell?limit=100&offset=0'
curl -s 'https://api.epsteingraph.com/api/documents/BLACKBOOK'
```

DOJ PDFs were downloaded with the Library's public age-verification cookie (`justiceGovAgeVerified=true`) from `https://www.justice.gov/epstein/files/DataSet%20{8..13}/{EFTA}.pdf`. EFTA02786756 was not found there; its mirror PDF is hashed and flagged in `SOURCE_HASHES.csv`.

---

## 7. Caveats

- Counts are dynamic; the DOJ Library page was last updated 11 December 2026 per its site. Re-run after any release.
- Duplicate copies inflate counts: 29 exact docs represent roughly 15 distinct items/events (6 Kafka copies, 2 Katie copies, 5 event-list copies, 2 JokeLand copies, 4 Palm Beach sidebar copies, etc.).
- `"Rosie"` and `"O'Donnell"` alone are ambiguous; never merge them with Rosie O'Donnell without context review. `"The View" AND Epstein` = 453 docs is dominated by the ordinary phrase "the view", not the TV show.
- `"The View" AND "Rosie"` = 2 and `"The View" AND "Rosie O Donnell"` = 2; both are press/memoir items, not contact.
- The DOJ Section 3 list is a statutory mention list, not a finding of contact or wrongdoing. The report itself warns names appear in "wide variety of contexts," including press reporting unrelated to Epstein/Maxwell.
- News reporting on O'Donnell's 2025–26 survivor advocacy is context; it is not evidence of past Epstein contact.
