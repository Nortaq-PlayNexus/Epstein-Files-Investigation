# Search Log — Britney Spears / Epstein records audit

**Date of searches:** 25 December 2026 (UTC)  
**Primary full-text index:** `https://epstein-data.com/api/corpus` — self-described as 1,416,831 documents / 2,915,593 pages; read-only, no API key. Exact phrase queries are FTS5-style; counts are for matching **documents** and **pages**. Search API returns up to 50 top results per query (no working offset pagination observed); counts from `/count` are the authoritative totals.  
**Secondary index:** `https://api.epsteingraph.com` — ~1.2M documents with AI summaries/entity linking. Used for discovery, document text and false-positive detection. Its automatic people-resolution produced false merges (see REPORT §5.1).  
**Flight index:** `https://epstein-data.com/api/corpus/flights` — 15,264 flights, 1991-04-25 to 2020-11-12.

## 1. Exact-phrase counts (Epstein-data index)

| Query | Matching docs | Matching pages |
|---|---:|---:|
| `"Britney Spears"` | 60 | 67 |
| `"Britney"` | 137 | 186 |
| `"Brittney Spears"` / `"Britany Spears"` / `"Brittany Spears"` | 0 / 0 / 0 | 0 |
| `"Britney Spears" AND Tramo` | 8 | 8 |
| `"Britney Spears" AND "Universal Music"` | 8 | 8 |
| `"Britney Spears" AND Sturges` | 1 | 1 |
| `"Britney Spears" AND Epstein` | 25 | 27 |
| `"Britney Spears" AND custody` | 6 | 6 |
| `"Britney Spears" AND 2011` | 11 | 11 |
| `"Britney Spears" AND 2001` | 4 | 4 |
| `"Britney Spears" AND conservatorship` | 0 | 0 |
| `"Britney" AND Tramo` | 10 | 10 |
| `"Britney" AND Sturges` | 1 | 1 |
| `"custody issue surrounding her kids"` | 8 | 8 |
| `"Neonatal ICU project"` | 9 | 9 |
| `"Neonatal ICU"` | 20 | 24 |
| `"Free Britney"` / `"Britney Jean"` / `"Saving Britney"` | 0 / 0 / 2 | 0 / 0 / 2 |
| `"Tom Sturges"` | 51 | 51 |
| `"Tom Sturges" AND Tramo` | 44 | 44 |
| `"Tom Sturges" AND Epstein` | 21 | 21 |
| `"Tom Sturges" AND "Britney Spears"` | 1 | 1 |
| `"Jason Gallucci"` | 4 | 4 |
| `"PiranhaKid"` | 1 | 1 |
| `"Mark Tramo"` | 1,104 | 1,299 |
| `"Institute for Music & Brain Science"` | 421 | 606 |
| `"Institute for Music and Brain Science"` | 58 | 61 |
| `"Florida Science Foundation"` | 737 | 1,014 |
| `"Grammy project"` | 4 | 4 |
| `"Grammy"` | 327 | 454 |
| `"Tommy Mottola"` | 800 | 864 |
| `"Madonna"` | 274 | 317 |
| `"David Blaine"` | 1,481 | 1,577 |
| `"Paris Hilton"` | 55 | 62 |
| `"Lindsay Lohan"` | 59 | 59 |
| `"Justin Timberlake"` | 29 | 30 |
| `"Christina Aguilera"` | 15 | 15 |
| `"will.i.am"` | 84 | 92 |
| `"Laura Wasser"` | 13 | 13 |
| `"Dr. Beard"` | 7 | 8 |
| `"Universal Music Publishing"` | 34 | 34 |
| `"Universal Music Publishing Group"` | 3 | 3 |
| `"Sony Music"` | 22 | 23 |
| `"RCA Records"` | 3 | 3 |
| `"Max Martin"` | 2 | 2 |
| `"Criss Angel"` | 1 | 1 |

### Zero-hit exact names (bounded negative)

`Jamie Spears`; `Lynne Spears`; `Lynn Spears`; `Bryan Spears`; `Jamie Lynn Spears`; `Lou Taylor`; `Lou M. Taylor`; `Louise Taylor`; `Louise M. Taylor`; `Louise Mary Taylor`; `Tri Star Sports`; `Larry Rudolph`; `Sam Lutfi`; `Jason Trawick`; `Cade Hudson`; `Robin Greenhill`; `Andrew Wallet`; `Jodi Montgomery`; `John Zabel`; `Mathew Rosengart`; `Brenda Penny`; `Timothy Benson`; `Johnny Wright`; `Dr. Luke`; `Kevin Federline`; `Sam Asghari`; `Charlie Ebersol`; `David Lucado`; `Alli Sims`; `Felicia Culotta`; `Adnan Ghalib`; `J.R. Rotem`; `Reg Jones`; `Columbus Short`; `Brett Miller`; `Samuel Ingham`; `Vivian Thoreen`; `Geraldine Wyler`; `Jive Records`; `Zomba`; `Zomba Records`.  
All returned **0 matching documents / 0 matching pages** in the epstein-data index on 25 Dec 2026.

*Note on a few borderline counts:* `"Max Martin"` (2 docs) = “G Max Martin Nowak” (Martin Nowak, EFTA02334310, EFTA02334447), not the songwriter. `"Criss Angel"` (1 doc) = a news clipping mentioning David Copperfield/Blaine. `"RCA Records"` (3 docs) = unrelated R. Kelly/Adam Lambert news. `"Florida Science Foundation"` (737 docs) is broad because the foundation funded many Epstein-related projects; it is not a Britney-specific count.

## 2. What the `"Britney Spears"` and `"Britney"` hits actually are

**`"Britney Spears"` — top matches (epstein-data, 50-result window; 46 unique doc IDs including duplicates from API pages; Epstein Graph adds a few more):**

- **Core thread (9 copies):** EFTA02029913, EFTA00904501, EFTA01153259, EFTA01157366, EFTA01787198, EFTA01836055, EFTA02033582, EFTA02535823, EFTA02682559 — all the 15–16 Feb 2011 Tramo/Epstein thread.
- **2010–2011 Tramo context:** EFTA02416739 (14 Oct 2010 Tom Sturges/Britney line).
- **PR bio:** EFTA00582637 (Jason Gallucci/PiranhaKid; Britney and David Blaine programmes).
- **Promotional/news/sidebar/book/legal (non-contact):** EFTA00429856, EFTA00429924, EFTA00430300, EFTA00430528 (Ticketmaster); EFTA00580885 (Amazon); EFTA00769583, EFTA00770555, EFTA00773918 (Jango); EFTA01079177 (Daily Mail sidebar); EFTA01091533 (Caesars litigation); EFTA02414054, EFTA02414250 (Classmates); EFTA02436652 (YouTube sidebar); EFTA02786766 & HOUSE_OVERSIGHT_014298 (Radar Online sidebar); EFTA02802036 (Daily Mail sidebar); EFTA02811311 (Daily Mail “Britney Spears out of psych report” sidebar in court exhibit); EFTA02816521 (expert report citation); EFTA02856083, DOJ-OGR-00031846 (MySpace sidebars); EFTA01682184, EFTA01726367 (news compilations); EFTA02016807 (spam); EFTA01720503 (adult ad “Britney”, different person context); EFTA02307095 (spam “Britney Andrews”); EFTA01652542, EFTA01652719 (Substack screenshots “Saving Britney”); EFTA00315128, EFTA02039071 (conference programs — will.i.am bio mentions Britney); HOUSE_OVERSIGHT_019120/019121/019126, 009059/009060/009065/009153/009154/009159 (James Patterson book excerpts); EFTA00079513, EFTA00144276, EFTA00144401, EFTA00144485 (complainant letters/emails).

**`"Britney"` only — 44 unique doc IDs in the 50-result window; includes the above plus victim-context and other-person references:**

- **Victim / phone-slip / deposition context (excluded):** EFTA00179301 (grand jury), EFTA02780292 (Marcinkova deposition), EFTA00086877, EFTA00173808, EFTA01082915, EFTA01256378, EFTA01304451, EFTA01305957, EFTA01308247, EFTA01308578, EFTA01333245, EFTA01333310, EFTA01338386, EFTA02729157, EFTA02729170, EFTA02856177, DOJ-OGR-00032922, DOJ-OGR-00031846, HOUSE_OVERSIGHT_000309, EFTA00257027, EFTA01682184 p.55, EFTA01720503 p.98, etc.
- **Other people named Britney:** EFTA02307095 (“Britney Andrews”); EFTA01720503 (classified ad); EFTA01652542/52719 (“Saving Britney” Substack recommendation); EFTA01333310/EFTA01333245 message pad context; see REPORT §5.

**Note:** Epstein-data `/search` returns max 50 results and ignores `offset`/`page`; counts come from `/count`. The docs above are the top 50 plus union with Epstein Graph (which surfaces additional lower-ranked documents like HOUSE_OVERSIGHT_009059 etc.). All are captured in the 60-doc count; not every one of the 60 was individually reviewed beyond summary/snippet level, but every unique doc found in the top results was classified into the categories above.

## 3. Epstein Graph cross-check (discovery only)

- Person `britney-spears`: **41 documents / 61 mentions / 19 emails / 0 flight logs**; aliases “Brimey Spears”, “Britney”, “Brittney”. It includes the eight phone-record/memo entries and the 2008 grand-jury transcript, because its entity resolution maps the first name “Britney” to Britney Spears. Those are victim-context documents, not Britney Spears.
- Person `tom-sturges`: **49 documents**. All located co-occurrences are Tramo-related; no email authored by Sturges to Epstein found.
- Person `md-phd-mark-tramo`: **282 documents** (person page) / 1,104 docs for “Mark Tramo” full-text.
- Other person pages: `david-blaine` 1,384 docs; `madonna` 128; `tommy-mottola` 678; `paris-hilton` 20; `lindsay-lohan` 34; `justin-timberlake` 12; `christina-aguilera` 3; `will-i-am` 33; `laura-wasser` absent as a page (13 docs in full-text index); `dr-beard` 12 docs; `britney-last-name-redacted` 6 docs (likely not Britney Spears; excluded).
- The Epstein Graph “Top connections” list (Jeffrey Epstein 26, MD PhD Mark Tramo 9, Ghislaine Maxwell 6, Martin redacted 5, Peter Mandelson 4, Jes Staley 4, etc.) is a **document co-occurrence count** that mixes victim-context records and news clippings; it must not be used as a relationship map.

## 4. Flight index check

- `GET /api/corpus/flights/person/Britney%20Spears` → `flight_count: 0`, empty flights.
- `GET /api/corpus/flights/person/Britney` → `flight_count: 0`.
- Flight index covers 15,264 flights (1991-04-25 to 2020-11-12). Bounded negative; manifests may be incomplete (see repo's flight-record work).

## 5. Reproducible queries (examples)

```
# counts
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Britney%20Spears%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22custody%20issue%20surrounding%20her%20kids%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Tom%20Sturges%22%20AND%20%22Britney%20Spears%22'
curl -s 'https://epstein-data.com/api/corpus/count?q=%22Jamie%20Spears%22'
curl -s 'https://epstein-data.com/api/corpus/flights/person/Britney%20Spears'

# page text (example: Marcinkova deposition, zero-indexed page 13)
curl -s 'https://epstein-data.com/api/corpus/document/EFTA02780292/13'
```

Primary DOJ PDFs were downloaded with the public age-verification cookie `justiceGovAgeVerified=true` (as set by DOJ's own age-verify script) and hashed — see `SOURCE_HASHES.csv`.

## 6. Caveats

- Index counts are dynamic; the DOJ Library was last updated 11 December 2026 per its site. Re-run counts if the Library changes.
- OCR quality varies between indexes; e.g., EFTA02029913's redacted parenthetical is absent from its text layer, while quoted copies show it; EFTA01836055 is OCRed by one index as “Brimey Spears”.
- “Zero hits” for a name is a bounded negative in one 2.9M-page index, not proof of non-existence in redacted, handwritten, withheld or unindexed records.
- No social-media claim is treated as evidence. Secondary reporting is used only for context and is labelled.
