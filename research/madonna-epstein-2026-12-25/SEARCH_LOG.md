# Search Log — Madonna / Epstein records audit

**Date of searches:** 25 December 2026 (UTC)  
**Primary full-text index:** `https://epstein-data.com/api/corpus` — self-described as 1,416,831 documents / 2,915,593 pages; read-only, no API key. Exact-phrase counts come from `/count`; `/search` returns up to 50 top results per query.  
**Secondary index:** `https://api.epsteingraph.com` — ~1.2 million documents with AI summaries/entity linking. Used for discovery only; its automatic entity resolution produced false merges ("Madonna"/"Madlena", religious art, case captions).  
**Flight index:** `https://epstein-data.com/api/corpus/flights/person/...` — covers 15,264 flights, 1991-04-25 to 2020-11-12.

---

## 1. Exact-phrase counts (epstein-data index)

| Query | Matching docs | Matching pages |
|---|---:|---:|
| `"Madonna"` | 274 | 317 |
| `"Madonna" AND Epstein` | 95 | 97 |
| `"Madonna" AND "Jeffrey Epstein"` | 76 | 78 |
| `"Madonna" AND Maxwell` | 3 | 3 |
| `"Madonna" AND "Ghislaine Maxwell"` | 3 | 3 |
| `"Madonna" AND "Peggy Siegal"` | 23 | 23 |
| `"Madonna" AND "Ian Osborne"` | 9 | 9 |
| `"Madonna" AND "Boris Nikolic"` | 7 | 7 |
| `"Madonna" AND "Deepak Chopra"` | 8 | 8 |
| `"Madonna" AND "Andres Serrano"` | 25 | 25 |
| `"Madonna" AND "Guy Ritchie"` | 12 | 12 |
| `"Madonna" AND "Guy Oseary"` | 13 | 13 |
| `"Madonna" AND "Elton John"` | 16 | 16 |
| `"Madonna" AND "Lady Gaga"` | 16 | 16 |
| `"Madonna" AND "Demi Moore"` | 11 | 12 |
| `"Madonna" AND "Sean Penn"` | 14 | 15 |
| `"Madonna" AND "Lourdes Leon"` | 3 | 3 |
| `"Madonna" AND "Harvey Weinstein"` | 21 | 23 |
| `"Madonna" AND "Woody Allen"` | 16 | 16 |
| `"Madonna" AND "Valentino"` | 11 | 11 |
| `"Madonna" AND "Venice"` | 24 | 24 |
| `"Madonna" AND "VIP"` | 30 | 30 |
| `"take her to Madonna"` | 28 | 28 |
| `"VIP lounge" AND Madonna` | 28 | 28 |
| `"Madonna" AND "86 and 1st"` | 10 | 10 |
| `"Madonna backstage"` | 5 | 5 |
| `"take her with me to Madonna"` | 5 | 5 |
| `"Madonna has to approve"` | 4 | 4 |
| `"Madonna is having"` | 6 | 6 |
| `"Just walking into Madonna"` | 4 | 4 |
| `"Madonna" AND "statue"` | 15 | 15 |
| `"Madonna statue"` | 9 | 9 |
| `"statue of Madonna"` | 3 | 3 |
| `"Deliver Madonna Statue"` | 6 | 6 |
| `"Lady Madonna"` | 4 | 4 |
| `"madonna on the way"` | 6 | 6 |
| `"TheGame"` | 1 | 1 |
| `"torture photo"` | 6 | 6 |
| `"Al Seckel" AND "Madonna"` | 2 | 2 |
| `"dinner with Madonna"` | 2 | 2 |
| `"Madonna manager"` | 10 | 10 |
| `"celebrity plates"` | 1 | 1 |
| `"Guy Oseary"` | 22 | 22 |
| `"Guy Oseary" AND Epstein` | 0 | 0 |
| `"Guy Oseary" AND Jeffrey` | 8 | 8 (all false matches to Jeffrey Katzenberg in diaries) |
| `"Guy Ritchie"` | 15 | 15 |
| `"Guy Ritchie" AND Epstein` | 14 | 14 |
| `"Lourdes Leon" AND Epstein` | 0 | 0 |
| `"Al Seckel"` | 1,374 | 1,705 |
| `"Peggy Siegal"` | 7,623 | 8,716 |
| `"Ian Osborne"` | 2,672 | 2,760 |
| `"Boris Nikolic"` | 14,561 | 16,355 |
| `"Deepak Chopra"` | 3,482 | 5,798 |
| `"Andres Serrano"` | 378 | 403 |
| `"Tancredi Marchiolo"` | 1,173 | 1,242 |
| `"Elton John"` | 173 | 262 |
| `"Demi Moore"` | 75 | 86 |
| `"Lady Gaga"` | 80 | 92 |
| `"Sean Penn"` | 87 | 101 |
| `"Harvey Weinstein"` | 606 | 746 |
| `"Guy Oseary"` flight index | 0 flights | — |
| `"Madonna"` / `"Madonna Ciccone"` / `"Madonna Louise Ciccone"` flight index | 0 flights each | — |
| `"Ian Osborne"` flight index | 4 flights (2012-02-11 to 2013-02-22) | — |

### Year slices for `"Madonna" AND <year>`

| Year | Docs / pages | Year | Docs / pages |
|---|---:|---|---:|
| 2009 | 21 / 21 | 2015 | 10 / 13 |
| 2010 | 13 / 13 | 2016 | 19 / 19 |
| 2011 | 52 / 57 | 2017 | 3 / 5 |
| 2012 | 49 / 53 | 2018 | 36 / 36 |
| 2013 | 23 / 26 | 2019 | 7 / 7 |
| 2014 | 18 / 23 | 2020 | 1 / 1 |
| 2021–2025 | 0 each | | |

---

## 2. Zero-hit exact phrases (bounded negatives)

The following returned **0 matching documents / 0 pages** in the epstein-data index on 25 Dec 2026:

- **Name variants:** `Madonna Ciccone`, `Madonna Louise Ciccone`, `Madonna Ritchie`, `Madonna Penn`, `Madonna Leon`.
- **Family / personal:** `Rocco Ritchie`, `Christopher Ciccone`, `Carlos Leon`, `Jesus Luz`, `Timor Steffens`, `Ahlamalik Williams`, `silvio ciccone`, `Joan Ciccone`, `Melanie Ciccone`, `Paula Ciccone`, `Martin Ciccone`, `Anthony Ciccone`.
- **Former management / PR / lawyers:** `Freddy DeMann`, `Caresse Henry`, `Liz Rosenberg`, `Angela Becker`, `Rosie O'Donnell` (also `Rosie ODonnell`), `Ingrid Casares`.
- **Other associates tested:** `Donna De Lory`, `Niki Haris`, `Stuart Price`, `Mirwais`, `Stephen Bray`, `Giorgio Moroder`, `Herb Ritts`, `Philip Berg`, `Yehuda Berg`, `Karen Berg`.
- **Entities / charities:** `Kabbalah Centre`, `Raising Malawi`; `"Madonna" AND "Kabbalah"` = 0; `"Madonna" AND "Raising Malawi"` = 0.
- **Others:** `"Madonna" AND "MDNA"`, `"Madonna" AND "Ray of Light"`, `"Madonna" AND "Evita"`, `"Madonna" AND "Desperately Seeking Susan"`, `"Madonna" AND "Dick Tracy"`, `"Madonna" AND "Truth or Dare"`, `"Madonna" AND "Into the Groove"`, `"Madonna" AND "Who's That Girl"`, `"Madonna" AND "Madame X"`.
- **Direct correspondence attempts:** `"From: Madonna"` returns 2 docs, both ordinary text ("CD covers from Madonna"; "from Madonna on South Beach"), **not** email headers. `"To: Madonna"` returns 44 docs, all body-text uses ("take her to Madonna", "to Madonna's concert", "to Madonna manager"), **not** message headers. No email in the index is sent by or addressed to Madonna.

*Note:* Zero hits remain bounded negatives. The corpus has OCR errors, redactions, image-only pages and withheld items; "Madonna" may appear in unindexed records or under nicknames ("Madge", "M.") not tested here.

---

## 3. Epstein Graph cross-check (discovery only)

- Person `madonna` (`https://api.epsteingraph.com/api/people/madonna`): **128 documents / 167 mentions / 116 emails / 0 flight logs / 595 co-occurrence "connections."** Document types: 116 email, 9 news clipping, 1 memo, 1 other, 1 photograph. Aliases merged: Madonna, Madlena, Magdalena, Malena (false merges; see below).
- Top co-occurrence nodes (not a relationship map): Jeffrey Epstein 107, Peggy Siegal 29, Barry Diller 19, Roman Polanski 17, Tom Hooper 15, Colin Firth 15, Al Pacino 14, Clooney 14, Geoffrey Rush 14, Lady Gaga 12, Ian Osborne 12, Elton John 12, Larry Gagosian 12, Woody Allen 11, Harvey Weinstein 10, James Franco 10, Diane Von Furstenberg 9, Natalie Portman 9, Amy Adams 9, Melissa Leo 9. These are document co-mentions mixing diaries, news, art catalogues and duplicates; **do not use them as a social graph**.
- The Epstein Graph list includes false merges: "Madlena" private friend emails, *United States v. Madonna* caption, old-master "Madonna and Child" appraisal hits, "Lady Madonna" religious statue emails, and redacted photo pages whose OCR reads "MADONNA" from signage. These are excluded in `REPORT.md` §9 and `NETWORK_MAP.md` §5.

---

## 4. How results were reviewed

1. Enumerated the 128 Epstein Graph `madonna` documents and downloaded page text for all 128 (`madonna-research/docs/`), extracting contexts around "Madonna"/"Madlena"/"Magdalena"/"Malena."
2. Pulled top full-text `/search` results for `"Madonna"` (50-result window; 49 unique IDs) and ran targeted queries for names, years, motifs and direct-action phrases ("dinner", "meet", "manager", "guest list", "approve", "tickets", "backstage", "concert", "statue", "Andres Serrano", "Guy Oseary", "Ian Osborne", "Peggy Siegal", "Deepak Chopra", "Al Seckel", "Guy Ritchie", "Maxwell", etc.).
3. Retrieved page text for core documents and inspected key threads in full (2009 Milan; 2011 Osborne; 2011 Venice; 2012 VIP lounge; 2013 party; 2016 Chopra; 2018 Serrano statue); companion copies were checked via index snippets and official DOJ PDFs where downloaded.
4. Downloaded 67 official DOJ PDFs, verified PDF magic bytes, hashed SHA-256, counted pages with PyMuPDF, and stored metadata in `SOURCE_HASHES.csv`. `EFTA02247982` was not found at DOJ DataSet 8–13 and was excluded.
5. Cross-checked flight index names and key public reporting/fact-checks (Vanity Fair, Artnet, Business Insider, Hollywood Reporter, Observador, Estadão Verifica, RadarOnline).

**Limitation:** The 274 full-text `"Madonna"` documents include more items than were read line-by-line. Every document in the core clusters, the Serrano statue cluster and the main false-positive categories was inspected; the remainder are incidental newsletters, art catalogues, news sidebars and court pages. All 128 Epstein Graph docs were machine-scanned for context, and the clusters were fully read.

---

## 5. Reproducible query examples

```bash
# Counts
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Madonna%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Madonna%22%20AND%20%22Guy%20Oseary%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Guy%20Oseary%22%20AND%20Epstein'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Madonna%20has%20to%20approve%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22take%20her%20to%20Madonna%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Madonna%22%20AND%20%22statue%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Madonna%20Ciccone%22'

# Page text (example: Kira D / Epstein 22 Oct 2012 message, page 0)
curl -s 'https://epstein-data.com/api/corpus/document/EFTA01892259/0'

# Flight index
curl -s 'https://epstein-data.com/api/corpus/flights/person/Madonna'
curl -s 'https://epstein-data.com/api/corpus/flights/person/Guy%20Oseary'
curl -s 'https://epstein-data.com/api/corpus/flights/person/Ian%20Osborne'

# Epstein Graph person page
curl -s 'https://api.epsteingraph.com/api/people/madonna?limit=100&offset=0'
```

DOJ PDFs were downloaded with the Library's public age-verification cookie (`justiceGovAgeVerified=true`) from `https://www.justice.gov/epstein/files/DataSet%20{8..13}/{EFTA}.pdf` and hashed locally; see `SOURCE_HASHES.csv`.

---

## 6. Caveats

- Counts are dynamic; the DOJ Library page was last updated 11 December 2026 per its site. Re-run counts if the Library changes.
- Different indexers OCR the same scans differently; duplicate copies inflate counts. None of the counts above should be read as independent corroboration.
- `"Madonna" AND ...` queries can match ordinary-language uses ("Madonna and Child", "Madonna/whore", "Santa Madonna"), art catalogues, newsletters and legal citations. All high-level counts require reading contexts.
- Epstein Graph's automatic person merge is not suitable for analysis without splitting `Madonna (singer)`, `Madonna (religious art)`, `Madlena (private person)` and `US v. Madonna`.
- Secondary reporting is dated 2013–2026 and is used for context only; primary PDFs control.
