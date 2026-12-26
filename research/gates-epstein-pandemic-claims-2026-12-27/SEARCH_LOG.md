# Search log — Gates–Epstein pandemic claims review (27 December 2026)

**Subject:** Review of the pandemic/depopulation/profiteering claims in Prof. Richard Werner's 4 March 2026 European Parliament speech (re-uploaded by The Economic Times on 23 December 2026) and the underlying Epstein–Gates documents.

## APIs and corpus method

- `https://epstein-data.com/api/corpus/search?q=...&limit=...` and `/api/corpus/document/{ID}/{page}` (0-based pages), 26–27 December 2026.
- `https://epstein-data.com/pdf/{ID}.pdf` downloaded for primary-page checks; PyMuPDF rendered pages to PNG; Tesseract OCR and visual inspection used to verify whether the **From** field was redacted in the 4 February 2011 email and to confirm the "Melanie" signature in the 3 March 2017 email.
- **Direct justice.gov PDF URLs returned HTML (age-verification/maintenance page) rather than PDFs on automated request;** the epstein-data PDF mirrors were used instead and the DOJ/DataSet URLs are recorded in the corpus metadata. No access control was bypassed.

## Queries run (selected)

- Core phrases: `"get rid of the poor"` (0), `"get rid of poor"` (3, same 2011 thread), `"get rid of poor people as a whole"` (3), `"how do we get rid of poor people"` (3), `"poor people"` (30; unrelated mostly), `"poor people" AND Gates`, `"poor people" AND Epstein`, `"depopulation"` (0), `"depopulation" AND Epstein` (0), `"population reduction" AND Gates` (0), `"Gates" AND "depopulation"` (0), `"Gates" AND "population control"` (6; book scans), `"reducing population" AND Gates` (1), `"population" AND Gates AND Epstein` (11), `"eugenics" AND Gates` (2; book/policy scans).
- 2011 thread: `"your neice"` (12), `"coming back in march for a day with me"` (1), `"ask him more questions"` (1), `"COOL!!!! I'm excited"` (0 due punctuation), `"your neice"` related IDs fetched.
- 2017 Strain/pandemic: `"pandemic"` (30 top results), `"pandemics" AND Gates` (30), `"pandemic" AND Gates` (30), `"pandemic" AND "Bill Gates"` (14), `"pandemic" AND "2017" AND Gates` (6), `"pandemic" AND "March 2017"` (7; none relevant), `"pandemic" AND "January 2017"` (5; none relevant), `"pandemic" AND "May 2017"` (4; includes DAF email), `"Strain" AND pandemic` (20; relevant: EFTA02381427, EFTA02657725), `"pandemic simulation"` (4), `"Strain pandemic"` (2), `"Strain" AND Gates` (11), `"simulation" AND "pandemic" AND Gates` (4), `"pandemic exercise"` (0), `"pandemic preparedness"` (11), `"preparedness" AND Gates` (27), `"Ebola" AND Gates` (30), `"Ebola" AND "stock"` (8), `"Ebola" AND "shares" AND Gates` (2), `"pandemic" AND "stock" AND Gates` (6), `"pandemic" AND "invest" AND Gates` (2), `"pandemic" AND "profit" AND Epstein` (8), `"pandemic" AND "philanthropy" AND Gates` (0), `"make money" AND "vaccine" AND Gates` (2), `"injecting people"` (0), `"Event 201"` (0), `"CEPI" AND Epstein` (0), `"CEPI" AND Gates` (0), `"fake pandemic"` (1; unrelated 2020 business email), `"profiteer" AND pandemic` (0), `"depopulation" AND Epstein` (0), `"Werner" AND Epstein` (8; unrelated surname).
- 2017 DAF thread: `"Donor Advised Fund" AND Gates` (30), `"pandemic etc"` (2), `"counter balance" AND Gates` (5), `"massive cuts in science"` (4), `"DAF" AND Nikolic AND 2017` (11).
- Vaccine/injection terms: `"vaccines" AND Gates AND Epstein` (28), `"vaccine" AND Gates AND Epstein` (5), `"vaccines" AND "Gates" AND "Epstein"`, `"inject" AND Gates AND Epstein` (1; unrelated), `"injecting people"` (0), `"make money" AND "vaccine" AND Gates` (2).
- `"Strain" AND Epstein` (8; unrelated uses + Strain items), `"pandemic simulation" AND Walker` (0), `"Werner" AND Epstein` (8; unrelated).
- Note: corpus search `count` fields are index result estimates and not exhibit-verified; duplicates recur across copies/datasets.

## Documents fetched/read

- **2011 thread:** EFTA01156952 (pp. 0–1), EFTA02020599 (pp. 0–1), EFTA01157206 (pp. 0–3), EFTA01800322, EFTA01800384, EFTA01156949, EFTA00645959, EFTA00645967, EFTA01989742. PDF pages rendered for EFTA01156952 p. 0 and EFTA01157206 p. 0 (From field visibly blacked out).
- **2017 Strain/Walker:** EFTA02381427 p. 0, EFTA02657725 pp. 0–1, EFTA01208568 pp. 0–1, EFTA01617419 p. 3–4, EFTA01612904 pp. 0–2, EFTA02365490 p. 0, EFTA02658584 pp. 0–1, EFTA01613044 pp. 0–3, EFTA01617428 pp. 0–1, EFTA01039786/87, EFTA01620736–742 (referred to in the House transcript; not separately fetched for this review).
- **2017 DAF:** EFTA01047058, EFTA02650418, EFTA00697005, EFTA02389903, EFTA01036262, EFTA01036222, EFTA00673347, EFTA02637228.
- **2015 IPI/pandemic:** EFTA01196853, EFTA02713877, EFTA00861674, EFTA00662105, EFTA00855459, EFTA00854590, EFTA01745511, EFTA02499005, EFTA00673034, EFTA02508079.
- **2012 population email:** EFTA02009906 pp. 0–1.
- **2014 Ebola tip:** EFTA00681308, EFTA01748308.
- **Gates House Oversight transcript, 10 June 2026:** downloaded PDF (138 pages), extracted text, searched for "pandemic" (0), "Strain" (0), "simulation" (0), "poor people" (0), "get rid of" (0), "Ebola" (0), "Melanie" (11), "Walker" (39), "bgc3/bgC3" (4), "vaccine" (13), "population" (4), "Nikolic" (171). Read context around Walker (pp. 42–44, 60–61), Boebert population/vaccine questions (pp. 80–83), and Khanna questions (p. 60).
- **European Parliament written question E-001080/26 and Commission answer:** downloaded PDF and extracted text (1 page).

## Public sources consulted (retrieval notes)

- YouTube oEmbed metadata for `phenlLJnWqs` (title, channel The Economic Times); YouTube watch page HTML was not useful for transcript; ET article page gave date/summary.
- Sociable (4–5 Mar 2026) full article; Unexpected Turns Substack (3 Apr 2026) full transcript; SpecialOrder "Strain at Davos 2017" full page; German Federal Ministry of Health press release (18 Jan 2017) full page; Scientific American (6 Aug 2020) full article; IPI "Preparing for Pandemics" (12 Sept 2015) full page; WHO SAGO news release (27 June 2025) full page; Snopes (6 July 2021) depopulation article full page; Roya News (6 Feb 2026) full page; EpsteinWiki fact check (22 Dec 2026) full page.
- AFP Fact Check `98LC7NQ`: direct fetch returned HTTP 403; read in full via `https://web.archive.org/web/2026id_/https://factcheck.afp.com/doc.afp.com.98LC7NQ`.
- WEF media page for the live simulation returned HTTP 403; not used. AFP, Scientific American, German Ministry, SpecialOrder and IPI supplied the Davos/2015 details.
- Tempo fact-check pages returned HTTP 403 to automated fetch; not read directly; cited only as referenced by AFP. Europe Commission answer read from EP PDF. UN Global Health Crises Task Force PDF was read only as a search-result extract.
- WABC Radio, Modernity News, ZeroHedge, Roys News, AA (Anadolu) excerpts were seen as search-result extracts; WABC/Modernity are cited only as examples of the Josephson attribution and the absence of Gates evidence.

## Limits and handling

- No private individuals were contacted; no redactions were reversed or bypassed. The sender of the 4 February 2011 message is redacted in the released page; we did not attempt to identify that person. The unrelated personal/film inquiry in the same thread is described only in general terms; the minor's details are not repeated here.
- Epstein's statements, third-party hearsay, Walker's proposals, Gates's testimony, anonymous sources and press reports are labelled as such. "Fake pandemic," "depopulation plan" and "pandemic profiteering plan" are not treated as established facts.
- Corpus counts are index snapshots and include duplicates/OCR variants; they are not exhibit-verified. Many DOJ files remain redacted or withheld; absence from this corpus does not prove a universal negative.
