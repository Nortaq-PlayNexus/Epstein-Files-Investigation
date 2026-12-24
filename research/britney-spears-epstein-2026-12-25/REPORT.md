# Britney Spears — Epstein-record trace and orbit audit (25 December 2026)

**Research date:** 25 December 2026  
**Repository base:** `main` at `b36e60f50c5a4a14be7df58c45eaf1bb352c5035`  
**Status:** Primary-record trace and bounded network audit. This is a source-led research report, not an allegation dossier. Inclusion, mention or co-occurrence is not evidence of contact, association, knowledge or wrongdoing.  
**Subject:** Britney Spears and people in her personal, business and entertainment orbit, tested against the released Epstein records.

---

## Executive assessment

**Finding: NO DIRECT EPSTEIN–BRITNEY SPEARS CONNECTION ESTABLISHED.** No email, letter, flight record, financial record, schedule entry, guest list or witness account located in this pass shows Britney Spears meeting, communicating with, travelling with, receiving money from, performing privately for, or knowingly associating with Jeffrey Epstein or Ghislaine Maxwell.

**What does exist.** The substantive documentary trace is a **single cluster of copies of one 15 February 2011 email** from neurologist **Dr. Mark Tramo** to Jeffrey Epstein (and Epstein's short reply). In it, Tramo — soliciting Epstein's financial support for his Institute for Music & Brain Science — writes that “my new pal at Universal Music has offered to send Britney Spears the Neonatal ICU project I sent the Florida Science Foundation in '09 (there's a custody issue surrounding her kids), since he is her publisher, but time has been prohibiting me from pursuing it.” Epstein replied only “You're great / Sorry for all the typos.” The phrase and the surrounding project appear in nine released copies of the thread; no later message in a 2.9-million-page full-text index mentions the Britney plan again.

**What it means.** The email records **Tramo's own statement of a possible third-party idea** — a Universal Music Publishing contact (most probably Tom Sturges, then EVP/Head of Creative at Universal Music Publishing Group, who had joined Tramo's institute board) had “offered to send” Britney Spears a neonatal-ICU music-research project. It does **not** show that anything was sent, received, read or acted on; that Britney Spears or her representatives knew Epstein or Tramo; that Epstein funded anything related to Britney; or that Britney Spears participated in any project. Her name appears as a **target/recipient of a third-party pitch inside an Epstein fundraising email**, not as a correspondent or associate.

**No support for viral claims.** The widely circulated claims that the files show Britney Spears was “cloned” or subjected to “neurological experiments” are **not supported by the documents**. The actual project was a proposed neonatal intensive care auditory-enrichment study for premature infants (“The Jeffrey Epstein Project for Brain Development in Critically-Ill Infants”, budget $502,080) — not cloning, not experiments on Britney Spears. The word “clone” does not appear in the relevant emails. Fact-checkers and news reporting reached the same conclusion (IBTimes, 6 Feb 2026; Factually, 16 Feb 2026; IBTimes, 4 Mar 2026).

**Orbit audit.** Several people in Britney Spears's wider orbit do have independent Epstein-side records — chiefly **Mark Tramo** (direct correspondent, fundraiser and medical adviser to Epstein), **Tom Sturges** (Universal Music Publishing executive and Tramo institute board member, probably the “new pal”), **David Blaine** (Epstein friend/associate), **Madonna** (Britney collaborator; Epstein's circle sought access to her party/VIP/backstage), **Tommy Mottola** (documented Epstein contact; Britney's Sony/Jive-era industry orbit), and — weakly — **Jason Gallucci/PiranhaKid** (PR executive whose 2002 bio sent to Epstein lists Britney and David Blaine as client programmes), **will.i.am**, **Laura Wasser**, **Paris Hilton**, **Lindsay Lohan**, **Justin Timberlake** and **Christina Aguilera**. **None of these records connects Britney Spears herself to Epstein.** By contrast, exact-name searches of the 2.9-million-page index returned **zero** documents for her parents, siblings, former managers, business managers, lawyers, conservatorship personnel and ex-partners listed in §6.

---

## 1. Method, sources and limits

### 1.1 Sources used

1. **Original DOJ Epstein Library PDFs**, downloaded directly from `justice.gov/epstein/files/...` on 25 December 2026 using the Library's public age-verification cookie, SHA-256 hashed, and inspected with PyMuPDF (text layer plus page-image renders for the key passage). See `SOURCE_HASHES.csv`.
2. **Epstein-data.com corpus API** (`https://epstein-data.com/api/corpus`): read-only full-text search over **1,416,831 documents / 2,915,593 pages**. Exact-phrase document/page counts were obtained from `/count` and top matching snippets/pages from `/search`, `/document` and the flight index. Counts are reproducible but are index counts, not complete forensic tallies.
3. **Epstein Graph** (`https://api.epsteingraph.com`): independent index of ~1.2 million documents with AI summaries and entity links. Used for discovery and cross-checking; its automatic entity resolution contains **false positives** (see §5).
4. **Existing repository research**: `research/beyonce-doj-section3-trace-2026-12-21/REPORT.md` (Tramo/Hit-Boy funding context §13; Madonna/Siegal schedule §20.5; David Blaine §83–84; Tommy Mottola §52–53), `research/primary-record-verification-2026-12-25/REPORT.md`.
5. **Public reporting** for context only: AP (13 Feb 2026), Los Angeles Times (12 Feb 2026), WIRED (24 Feb 2026), Daily Bruin (15 Mar 2026), PRWeek (22 Feb 2002), IBTimes/fact-check reporting. All secondary reporting is labelled as such.

### 1.2 Privacy and handling

- No redactions were reversed. No private individual was contacted. No FOIA or court filing was made.
- Victim redactions are respected. The separate case participant referred to in some records by the first name “Britney” is **not** Britney Spears and is treated as a protected victim/witness reference (see §5.1); identifying details are not reproduced.
- Unverified complainant emails and tabloid clippings are logged as excluded/incidental, not used to allege anything about any person.
- The analysis does not rely on social-media screenshots as evidence.

### 1.3 Key limitations

- The DOJ Library's own warning applies: portions of the scanned corpus are not reliably searchable (handwriting, image-only pages, redacted words, OCR errors). A negative text search is a **bounded** negative, not proof of non-existence.
- The Epstein-data index is broad but not the complete universe; different indexers OCR the same scans differently (for example, “Britney” appears as “Brimey” in some copies).
- The central 2011 email records **what Tramo wrote**, not the truth of the underlying arrangements. Its “custody issue” parenthetical is a third-party remark by Tramo, not a finding about Britney Spears or her children.
- Public reporting on Tramo's funding and medical role is treated as reporting, except where the underlying checks or emails were independently verified here.

---

## 2. The core documentary cluster: the 15–16 February 2011 Tramo email

### 2.1 The message

**EFTA02029913** — Dataset 10, one page, 113,788 bytes, SHA-256 `cad5d081c89b279d8f926407871514c9e966bd1a7c22bb52efa51a838884c342`.

Headers as printed:

- **To:** `jeevacation@gmail.com [jeevacation@gmail.com]; Epstein [jeevacation@gmail.com]`
- **From:** Mark Tramo MD PhD
- **Sent:** Tue 2/15/2011 9:09:20 PM
- **Subject:** To JEE - Thanks, with apologies

The letter is a fundraising and relationship pitch written after a phone call with Epstein:

> “Jeffrey - Thanks for taking the time to call me - I hope you don't think I was too presumptuous - I thought I should at least ask for your support before moving on buying that practice. …”
>
> “I'm attaching my CV in the hope you might think I wouldn't be a superfluous ‘investment’/charity likethose you referred to in our conversation. Also, The Institute for Music & Brain Science is a 4942(j)3 private operating foundation, not a 501(c)3: 4942(j)3's can fund their own research projects. We'd use some of the initial funds for a perception and ERP lab, so not all (of the initial) would go to salary and, as usual, I would have a small army of students staffing The Institute, a la the attached picture a sent you with a thank you note back in December. (There's already a number from my class asking to do some projects with me.) **The salary would free me up to write some grants - e.g., my new pal at Universal Music has offered to send Britney Spears the Neonatal ICU project I sent the Florida Science Foundation in '09 [REDACTED IN THIS COPY], since he is her publisher, but time has been prohibiting me from pursuing it.**”
>
> “I'm looking forward to seeing you and having some fun here in 1-2 wks. If you happen to be here on Wed 3/2 or 3/9, please join me in my class at Schoenberg. Maybe you'd like to come to the Aspen Ideas Festival in June? … Be well and please don't hesitate to call me about your back any time. I'm buds with one of the best spine surgeons in the country, should it come to that. / Peace & Love, / Mark”

**Redaction discrepancy.** In EFTA02029913, the parenthetical between “in '09” and “), since he is her publisher” is covered by two solid black redaction bars. In the other copies below, the corresponding parenthetical is readable: “(there's a custody issue surrounding her kids)”. The redaction is therefore copy-specific, not a universal DOJ redaction of the phrase.

### 2.2 The reply and the duplicated copies

Epstein replied **the same evening** — **EFTA00904501** (Dataset 9, one page, 70,241 bytes, SHA-256 `56d333d67358dd10ff3a26a380fac723224cd6dbe351be1f9aef621178f243b3`):

- **From:** jeffrey epstein `<jeevacation@gmail.com>`
- **To:** Mark Tramo MD PhD
- **Subject:** Re: To JEE - Thanks, with apologies
- **Date:** Tue, 15 Feb 2011 21:13:15 +0000
- **Body:** “You're great / Sorry for all the typos .Sent from my iPhone”

It quotes the full Tramo letter, **including** “(there's a custody issue surrounding her kids)”. No substantive response to the Britney/Neonatal ICU passage appears. There is no reply in this document agreeing to fund the project or to contact anyone about Britney Spears.

The same thread survives in nine released copies across Datasets 9, 10 and 11. They are **one email thread, not independent corroboration**:

| Copy | What it is | Date/time as printed | Pages / bytes | Parenthetical visible? |
|---|---|---|---|---|
| **EFTA02029913** | Tramo original to Epstein | Tue 2/15/2011 9:09:20 PM | 1 / 113,788 | **No — redacted in this copy** |
| **EFTA01153259** | Tramo original to Epstein | Tue, 15 Feb 2011 21:09:20 +0000 | 1 / 63,987 | Yes |
| **EFTA01836055** | Tramo original to Epstein (OCR “Brimey Spears”) | Tue 2/15/2011 9:09:20 PM | 1 / 113,916 | Yes |
| **EFTA00904501** | Epstein reply quoting original | Tue, 15 Feb 2011 21:13:15 +0000 | 1 / 70,241 | Yes |
| **EFTA02535823** | Epstein reply quoting original | Tuesday, February 15, 2011 9:13 PM | 2 / 124,541 | Yes |
| **EFTA02682559** | Epstein reply quoting original | Tuesday, February 15, 2011 9:13 PM | 2 / 124,581 | Yes |
| **EFTA01157366** | Tramo follow-up “quick question” quoting Epstein's reply | Wed, 16 Feb 2011 20:40:08 +0000 | 2 / 100,423 | Yes |
| **EFTA01787198** | Tramo follow-up “quick question” quoting Epstein's reply | Wednesday, February 16, 2011 8:40 PM | 2 / 135,527 | Yes |
| **EFTA02033582** | Tramo follow-up “quick question” quoting Epstein's reply | Header OCR: “Wed 2/18/2011 8:40:08 PM” (matches the 16 Feb follow-up; weekday/date OCR inconsistency) | 2 / 163,732 | Yes |

Hashes for all copies are in `SOURCE_HASHES.csv`.

### 2.3 The 16 February “quick question” follow-up

In **EFTA01157366 / EFTA01787198 / EFTA02033582**, Tramo asks Epstein for introductions to potential donors for a named professorship at UCLA or Cedars-Sinai. He offers an example: **“The Tommy Mottola Professor of Music & Neuroscience at UCLA, or someone else?”** The email quotes his own 15 February message (including the Britney/parenthetical passage) and Epstein's “You're great” reply. The only Britney content is the quoted original; the new message is about fundraising.

### 2.4 Why this is only a third-party pitch

1. **Author and recipient.** Tramo wrote to Epstein. **Neither Britney Spears nor any representative of hers is a sender or recipient.**
2. **Hearsay layered.** Tramo attributes the idea to an unnamed “new pal at Universal Music” who “has offered to send” the project. The document does not contain the pal's own words, a date for the offer, or any confirmation from Britney's side.
3. **No follow-through located.** A full-text search for `"Neonatal ICU project"` returns **9 documents** — all copies of this thread. `"custody issue surrounding her kids"` returns **8 documents** — all copies. `"Britney Spears" AND Tramo` returns 8 documents (the thread copies plus EFTA02416739; two further copies with broken OCR “Spea-s” appear in `"Britney" AND Tramo`, 10 documents). **No later email, reply, calendar entry, invoice, travel record or third-party confirmation refers back to sending the project to Britney Spears.**
4. **Epstein's reply is non-substantive.** “You're great / Sorry for all the typos” neither accepts nor acts on the Britney passage.
5. **The project is an infant-health research proposal, not anything done to Britney.** See §3.

**Evidence classification:** DOCUMENTED (primary record) that Tramo wrote this sentence to Epstein. DOCUMENTED (primary record) that copies differ on redaction. **UNVERIFIED** whether the unnamed Universal contact made the offer; **NOT ESTABLISHED** whether anything was sent, received or acted upon; **NOT ESTABLISHED** any Britney–Epstein contact or relationship.

---

## 3. What the “Neonatal ICU project” actually was

The project is documented independently of the Britney email:

- **EFTA00296820** — 17-page grant proposal (Dataset 9; 1,449,974 bytes; SHA-256 `f332b099…0201e2`). Cover page and title: **“The Jeffrey Epstein Project for Brain Development in Critically-Ill Infants — Effects of Early Auditory Enrichment on Language Acquisition and Cognitive Development in Critically-Ill Premature Infants.”** Proposal to the **Jeffrey Epstein Foundation**; Principal Investigator **Mark Jude Tramo MD PhD**; co-investigators Nicholas T. Zervas, Jonathan Cronin, Margaret Settle, Stella Kourembanas; institution **The Institute for Music & Brain Science**; **total budget $502,080**; length of study 2 years; 300 subjects (24–60 weeks gestational age at enrollment). The text describes a randomized clinical trial of auditory enrichment (speech, lullabies, music) in Neonatal ICU patients, measuring neurophysiological, behavioral, immunological and endocrinological endpoints.
- **No mention of Britney Spears, cloning or neurological experiments on any singer** appears in EFTA00296820. “Neonatal” occurs 18 times; “Britney” and “Sturges” zero.
- **2010 emails** show Tramo describing the same work to Epstein: “this summer am finally getting the Grammy project on the critically-ill infants off the ground at UCLA” (**EFTA02530296**, **EFTA02411116**, **EFTA02403481**, 24 June 2010).
- **WIRED** (24 Feb 2026) reports that the $502,080 proposal “never came to fruition”; **Los Angeles Times** (12 Feb 2026) reports Epstein gave at least $125,000 to Tramo's institute; **AP** (13 Feb 2026) reports Tramo estimated he received about $200,000 from Epstein for research. These are reporting figures, not an audited total.

**Verified funding records in this pass (separate from any Britney-specific purpose):**

- **EFTA00927139** (Dataset 9; 2 pp.; 95,661 bytes). Jeffrey Epstein to Richard Kahn, **27 Dec 2011 17:05:46 +0000**, forwarding Tramo's thanks for “your 2011 pledge to The Institute for Music & Brain Science when we spoke over the phone last week”. Epstein's covering line: **“25k”**. The email does not mention Britney Spears or the Neonatal ICU project.
- **EFTA00802982** (Dataset 9; 2 pp.; 343,054 bytes). Image of cheque no. 307 dated **2/6/2017** from **Gratitude America, Ltd** (Deutsche Bank Trust Company Americas) payable to **The Institute for Music & Brain Science** (Mark Tramo MD PhD, 2220 Lynn Road, Suite 300, Thousand Oaks, CA 91360) for **$100,000.00**, with a FedEx label page. No Britney Spears reference.
- External reporting adds earlier support and Tramo's estimate of ~$200,000, but no record located ties any Epstein donation to Britney Spears or to the Neonatal ICU project specifically.

**Consequence for the Britney hypothesis:** the “Neonatal ICU Project” in Tramo's 2011 email is a real proposed infant-auditory-enrichment research programme at his institute. There is no evidence it involved Britney Spears as a subject, clinician, funder or participant; there is no evidence it was sent to her. The only connection between the project and Britney Spears is Tramo's stated hope that his Universal Music contact might send it to her — a pale, one-line third-party mention.

---

## 4. Who was the “new pal at Universal Music”?

### 4.1 Probable identification: Tom Sturges

The 15 February 2011 email does not name the “new pal”. Two earlier primary emails point to **Tom Sturges**, then **Executive Vice President / Head of Creative at Universal Music Publishing Group**:

- **EFTA02530296 / EFTA02411116 / EFTA02403481** (Tramo to Epstein/Groff, 24 June 2010): “I was nominated for the Board of Governors at the National Academy of Recording Arts & Sciences and have grown close to Head of Creative at Universal Music, **Tom Sturges** - he joined our Institute's Board last month…” (The same email mentions the “Grammy project on the critically-ill infants” at UCLA.)
- **EFTA02412688** (Tramo to Epstein, 16 June 2010): “i've become good pals with torn [Tom] sturges, head of creative at universal music, who nominated me for a governship at the national academy of recording arts & sciences last month…”
- **EFTA02416739** (Tramo to Epstein, 14 October 2010): “my new relationship with Universal Music Publishing: The Head of its Creative Dept, **Tom Sturges**, whom I met when I spoke last year at the National Academy of Recording Arts & Sciences … recently joined the Board of The Institute for Music & Brain Science. **He is the Universal exec who auditions songwriters and sends the acceptable songs to Universal artists - everyone from Britney Spears to Jennifer Lopez to Celine Dion.**”

**Assessment:** Tom Sturges is the most probable referent of “my new pal at Universal Music” in the February 2011 email: he was Tramo's “new pal” at Universal Music, he was Head of Creative, and Tramo describes him as the executive who sends material to Universal artists including Britney Spears. **This is a contextual identification, not an explicit one**; the February 2011 email itself does not name Sturges categorically. It is also not established that Universal Music was Britney Spears's publisher personally for all her works; UMPG's current public catalogue page lists **Britney Spears** among the artists whose catalogues it represents, and Tramo's email asserts “he is her publisher”. Treat the publishing relation as documented for UMPG at the corporate level / claimed in Tramo's email, not proven as to every song.

### 4.2 Sturges's Epstein record

- **EFTA02530296** (24 Jun 2010), **EFTA02411116** (25 Jun 2010), **EFTA02403481**, **EFTA02412688** (16 Jun 2010): Tramo tells Epstein that Sturges joined his institute's Board and nominated him at NARAS. Epstein was sent these messages (and the forwarded copies reached Groff/Epstein).
- **EFTA00732856**, **EFTA00737534**, **EFTA00894696**, **EFTA01817310**, **EFTA02407270**: 2010 threads where Tramo repeats to Epstein that “Tom Sturges, Head of Creative at Universal Music has joined the Board” of IMABS.
- **EFTA01026734** (11–12 Sep 2017): Tramo emails New York Post columnist Richard Johnson about Epstein's philanthropy; Epstein is **Cc:** and **Tom Sturges** also appears in the Cc list along with Robert Freeman, Nick Zervas and others. This shows Sturges on one later email chain with Epstein, via Tramo; it is not a direct substantive exchange.
- **EFTA02683525 / EFTA01153892 / EFTA01122614**: UCLA course syllabi listing Tom Sturges as guest faculty alongside Tramo's course; not Epstein-related.
- Search results: `"Tom Sturges"` → **51 documents / 51 pages** in the 2.9-million-page index; `"Tom Sturges" AND "Britney Spears"` → **1 document** (EFTA02416739, the 14 Oct 2010 Tramo email); `"Tom Sturges" AND "Tramo"` → **44 documents**; `"Tom Sturges" AND "Epstein"` → **21 documents** (mostly Tramo emails bearing an Epstein confidentiality footer or mentioning Epstein).

**Limits:** No email **from** Tom Sturges to Epstein was located; no message of Sturges agreeing to send anything to Britney Spears was located. His documented Epstein-side exposure is as Tramo's associate/board member and a recipient/cc on Tramo's messages. His relationship to Britney Spears in the reviewed record is only Tramo's description of Universal's creative pipeline and UMPG's catalogue listing.

---

## 5. Excluding the false positives

### 5.1 The “Britney” in 2004–2005 message pads / phone slips is a different person

Epstein Graph lists 41 documents for Britney Spears and includes six phone-record/memo entries plus the 2008 grand-jury transcript. Those are **not** Britney Spears:

- **EFTA00179301** (Dataset 9; 65 pp.; 5,264,324 bytes; SHA-256 `9db573f7…656f1e0`): a 2008-03-18 FBI Special Agent grand-jury transcript. At PDF p.52 (page stamp EFTA00179352) the witness explains a message pad entry: “Britney would like to work at 4:00 p.m. if possible…” and confirms the note was written by Sarah Kellen to Epstein. Earlier in the same transcript, “Jane Doe Number Ten” is described; the transcript ties the first name “Britney” to that minor victim/witness. This is a victim reference, not the singer.
- **EFTA02780292** (2010 civil deposition of Nadia Marcinkova, *Jane Doe v. Epstein*): at p.13–14, counsel's question refers to a phone message “Ashley cannot work today and Britney will be here at 4:00 p.m.” and describes “Britney” as “another underage minor female.” The deponent invoked the Fifth Amendment. Counsel's question is an allegation/characterisation, not a finding, but it confirms the name “Britney” in the scheduling notes belongs to the victim/message-pad context, not Britney Spears.
- **EFTA01333310** (Dataset 10; 3 pp.; 933,066 bytes): a rental-car “Notice to Renters” page and photographs of notes on Epstein letterhead. One handwritten note lists times — “10:00 Dr. Beard”, “4:00 Ashley” — and says someone is trying to move Ashley's appointment so that “Britney could work at 6:00” (handwriting/OCR varies; parallel copies EFTA01333245, EFTA02729157, EFTA02729170, DOJ-OGR-00032922). The names “Ashley”, “Vanessa” and “Dr. Beard” belong to the same scheduling/phone-message context as the victim “Britney”. **This is not a Britney Spears appointment.**
- **EFTA00086877** (6-page FBI FD-302) and **EFTA00173808** (8-page FBI interview notes) mention a “Britney”/“BRITNEY” as a possible other girl in the victim witness's account; **DOJ-OGR-00031779, -00031785, -00032038, -00032476, -00032490, -00032925, -00032946, -00032958** and related message-pad images likewise come from this victim-context material. They are **excluded** from the Britney Spears corpus.
- **Consequence:** Epstein Graph's “Top connections” for Britney Spears (Jeffrey Epstein 26, Mark Tramo 9, Ghislaine Maxwell 6, Martin redacted 5, Peter Mandelson 4, Jes Staley 4, Donald Trump 4, Jean Luc Brunel 4, Bill Clinton 4, Rupert Murdoch 4, Sergey Brin 4, etc.) are **document co-occurrence counts, not contacts**. They blend (a) news clippings/book excerpts that mention Britney Spears with (b) victim-context documents that use the first name “Britney”. None of those pairings should be used to suggest an Epstein–Britney Spears relationship.

### 5.2 Other false positives

- **“Tri Star”** in Epstein's mail is mostly **TriStar car service** (e.g., Bedford/Jet Aviation pickups: EFTA02052512, EFTA02058403, EFTA02068916, EFTA02068936, EFTA02058023, EFTA02058057, EFTA02058074, EFTA02068952). It is **not** Lou Taylor's Tri Star Sports & Entertainment. Exact searches for `"Tri Star Sports"` return zero.
- **“Jamie-Lynn”** hits refer to actress **Jamie-Lynn Sigler** (Sopranos) in 2009 Rothstein Ponzi-scheme press clippings (EFTA02434746, EFTA02434095, EFTA00767557, EFTA00767709), not Jamie Lynn Spears.
- **“Spears”/“Spear” surname hits** are dominated by **William “Bill” Spear**, a disaster-relief nonprofit contact of Epstein/Groff (e.g., EFTA00381007, EFTA02200580, EFTA02504721, EFTA00370702, EFTA02568525), not Britney.
- **“Max Martin”** returns 2 documents that are actually “G Max Martin Nowak” (Martin Nowak; EFTA02334310, EFTA02334447), not the songwriter Max Martin.
- **“Criss Angel”** (1 hit) is a passing David Blaine/David Copperfield reference in a news clipping (EFTA01197789 p.12); **“RCA Records”** (3 hits) is unrelated news (R. Kelly; Adam Lambert); **“Jason Alexander”** (7 hits) is a common name and not evidence about Britney's first husband.
- **“Britney Spears” promo/news docs** are not contact evidence: Ticketmaster newsletters (EFTA00429856, EFTA00429924, EFTA00430300, EFTA00430528), Amazon marketing (EFTA00580885), Jango chart newsletters (EFTA00769583, EFTA00770555, EFTA00773918), Classmates.com birthday lists (EFTA02414250, EFTA02414054), spam email “Britney Spears did it” (EFTA02016807), MySpace sidebar pages (EFTA02856083, DOJ-OGR-00031846, DOJ-OGR-00031908), James Patterson *Filthy Rich* book excerpts (HOUSE_OVERSIGHT_019111/019120/019121/019126 and duplicates 009059/009060/009065/009153/009154/009159), Radar Online sidebars (EFTA02786766, HOUSE_OVERSIGHT_014298), Daily Mail sidebar items (EFTA02802036 p.14; EFTA02811311 p.2), Substack screenshot (“Saving Britney”, EFTA01652542 p.14 / EFTA01652719 p.4), a Myspace search/list page, and a YouTube related-video sidebar (EFTA02436652). They show only that her name appears in media/ads captured in the production.
- **Third-party litigation**: **EFTA01091533** is a 212-page Caesars Entertainment noteholders' complaint. It mentions Britney Spears's multi-year Planet Hollywood performance contract in the context of the noteholders' EBITDA-projections and asset-transfer dispute among Caesars's sponsors — a non-Epstein corporate dispute; not evidence of any Epstein–Britney link.

---

## 6. People around Britney Spears: exact-name search results and documented Epstein-side records

### 6.1 Family, management, legal, conservatorship and personal circle — bounded negative

The following exact phrases returned **0 documents / 0 pages** in the 2.9-million-page index on 25 December 2026:

| Category | Names with zero exact-phrase hits |
|---|---|
| Family | “Jamie Spears”, “Lynne Spears”, “Lynn Spears”, “Bryan Spears”, “Jamie Lynn Spears” |
| Management / agency | “Larry Rudolph”, “Sam Lutfi”, “Jason Trawick”, “Cade Hudson”, “Adam Leber”, “Johnny Wright”, “Nancy Carson” |
| Business management / conservatorship | “Lou Taylor”, “Lou M. Taylor”, “Louise Taylor”, “Louise M. Taylor”, “Louise Mary Taylor”, “Tri Star Sports”, “Robin Greenhill”, “Andrew Wallet”, “Jodi Montgomery”, “John Zabel” |
| Legal | “Mathew Rosengart”, “Brenda Penny” (judge), “Samuel Ingham”, “Vivian Thoreen”, “Geraldine Wyler” |
| Medical / personal | “Timothy Benson”, “Sam Asghari”, “Kevin Federline”, “Charlie Ebersol”, “David Lucado”, “Alli Sims”, “Felicia Culotta”, “Adnan Ghalib”, “J.R. Rotem”, “Reg Jones”, “Columbus Short”, “Brett Miller” |
| Music collaborators / labels | “Jive Records”, “Zomba”, “Zomba Records”, “Dr. Luke” |

These are **bounded negative results**: they mean the phrase does not appear in the indexed text of the released DOJ corpus as of 25 Dec 2026. They do not prove that a person never met anyone, and OCR-redacted or unindexed materials could exist. Some names are common and might be missed by OCR; conversely, none of these people was found in a context tying them to Epstein.

**Viral Lou Taylor claim:** An anonymous email read by Candace Owens in November 2025 alleged Lou Taylor was associated with Epstein. No primary document located in the 2.9M-page index contains “Lou Taylor”, “Louise Taylor” or “Lou M. Taylor”; the “Tri Star” hits are a car service. The claim is therefore **unsubstantiated** in the reviewed record and should not be repeated as fact.

### 6.2 People with *independent* Epstein-side records who are also in Britney Spears's orbit

| Person | Relation to Britney Spears (public record) | Independent Epstein-side record (verified) | Does it connect Britney to Epstein? |
|---|---|---|---|
| **Dr. Mark Tramo** (neurologist; IMABS founder/director) | None known personally. Authored the Feb 2011 email naming Britney as recipient of his neonatal-ICU project via a Universal contact. | Extensive: 1,104 docs in index; 2010–2019 correspondence, fundraising for IMABS, $25,000 pledge (2011; EFTA00927139), $100,000 Gratitude America cheque (2017; EFTA00802982), personal medical advice on Epstein's MRI/EMG (2016–17: EFTA02459432, EFTA02048082, EFTA00445027, EFTA02048242, EFTA02048228). | **No direct link.** Tramo's Britney reference is a one-line third-party funding/pitch context; no follow-through located. |
| **Tom Sturges** (EVP/Head of Creative, Universal Music Publishing) | Tramo's probable “new pal” who offered to send Britney the neonatal-ICU project; UMPG (his employer) currently lists Britney Spears in its catalogue; Tramo calls him the exec who sends songs to “Universal artists — everyone from Britney Spears to…” | Joined IMABS board (2010 per Tramo's emails); repeatedly named in Tramo's messages to Epstein (near-predicate “Tom Sturges” 51 docs); cc on 12 Sep 2017 Tramo→Richard Johnson email that copied Epstein (EFTA01026734). No email from Sturges to Epstein located. | **No direct link.** No evidence Sturges sent the project or communicated with Britney about Epstein; his Epstein exposure is through Tramo's institute. |
| **Jason Gallucci / PiranhaKid (Hill & Knowlton)** | PR executive; his 2002 bio says PiranhaKid oversaw “brand ambassadorial programmes involving Kylie Minogue, Britney Spears, Sara Cox, Sophie Anderton, David Blaine, Adrianna Sklennaricova and David Beckham”. PRWeek (22 Feb 2002) confirms PiranhaKid was hired to promote Britney's film *Crossroads* in the UK. | Bio and covering email (Martin Blair, Hill & Knowlton, 18 Apr 2002) were sent to a redacted recipient in Epstein's mailbox (EFTA00578618 / EFTA00580508; bio EFTA00582637). No evidence of contact after that or any link between this PR pitch and Britney Spears. | **No.** Historical PR-agency overlap only. |
| **David Blaine** (magician) | Shared PiranhaKid client history with Britney in 2002 bio (above). No other Britney-specific link located in the corpus. | Documented Epstein associate: direct emails and meeting plans (e.g., EFTA01897140, EFTA00396203, EFTA00718657); FBI FD-302 witness account of a model's introduction via Blaine (EFTA01245521 / EFTA00153851); 2015 O-1 visa support request (EFTA00856020 / EFTA01192840 / EFTA02674762; also in repo §83–84). | **No.** Shared PR agency is not an introduction to Epstein; no record shows Blaine brought Britney into Epstein's circle. |
| **Madonna** (singer; Britney collaborator) | Public performance collaboration: 2003 MTV VMA performance and “Me Against the Music” duet; Madonna appeared with Britney at awards events. | Epstein-circle records show efforts to access Madonna's orbit: **EFTA00668282** — Boris Nikolic to Epstein, 24 Feb 2013: “Madonna is having a big party at her house. Do you know how we could get in? It is after Elton john's”; **EFTA01892259** — 22 Oct 2012: “what time you with … today? can I still [bring] her around 7-7.15 pm to take her to Madonna's concert to VIP lounge with VIP people?”; **EFTA00772743** — 13 Jul 2009: “Might see [redacted] today and take her with me to Madonna backstage... (she is doing show in Milano) ... Are you out of jail???”; repo §20.5 notes Siegal's Oscar-weekend itinerary sent to Epstein listing Madonna among event names. | **No.** The Epstein-side material is about access to Madonna events/backstage, not a direct relationship; it does not mention Britney. No record links Britney through Madonna to Epstein. |
| **Tommy Mottola** (music executive) | No direct Britney–Mottola relationship located. Industry context: Mottola chaired Sony Music Entertainment (1998–2003) while Britney's early records were released on Jive, then distributed by BMG (a rival major); after Mottola left Sony, Jive/Zomba came under Sony BMG (2004) and later Sony Music. Tramo used “The Tommy Mottola Professor of Music & Neuroscience” as a hypothetical UCLA chair. | Documented Epstein contact; repo §§52–53 and ~800 indexed docs (Epstein emails with Mottola, civil-litigation references to friendship/acquaintance, etc.). | **No.** Industry adjacency + Tramo's hypothetical chair name do not connect Britney to Epstein. |
| **will.i.am** (musician/producer; Britney collaborator) | Public collaboration: Britney's *Femme Fatale* songs (“Big Fat Bass”, 2011) and “Scream & Shout” (2012). | 84 docs index; appears in Epstein's circle emails about a Sept 2012 event (“Especially will.i.am” liked it — EFTA00662263; reply EFTA01885897), in Wurman conference programs listing him (EFTA00315128, EFTA02039071), and in the Ellinika Hoaxes/reporting context as not tied to Britney. | **No.** No record connects Britney to Epstein through will.i.am. |
| **Laura Wasser** (family-law attorney; represented Britney in her 2006 divorce) | Public lawyer-client representation (widely reported; not itself from the Epstein corpus). | Name appears **13 times** in the Epstein index, all as an entry on the **Women in the World Summit 2018** participant list (Tina Brown event, April 12–14, 2018) that Lawrence Krauss / Michael Wolff / Tina Brown circulated in emails to Epstein (e.g., EFTA00840948, EFTA02479486, EFTA00840961, EFTA02481004, HOUSE_OVERSIGHT_011904). | **No.** A name on a conference participant list is not contact or association with Epstein. |
| **Paris Hilton** (socialite; Britney's friend/peer) | Public friendship/celebrity-peer context. | 55 docs mostly news clippings (grand-jury coverage, Palm Beach Post). One personal email: EFTA01855089 (31 Aug 2011), a redacted sender tells Epstein they “ran into Paris Hilton in Costes hotel lobby, in the same area where I met you.” | **No.** Lobby sighting; no evidence of Hilton–Epstein association or Britney link. |
| **Lindsay Lohan** (actress; tabloid-era peer) | Not shown to be a close friend; same tabloid ecosystem. | 59 docs; June 26, 2011 modeling emails by Ramsey Elkholy to Epstein mention “IMG took a pass a few weeks ago when I proposed Lindsay Lohan” (EFTA00689956) — speaker's statement; other hits are news/media. | **No.** At most a mention in a modeling-agency pitch; nothing on Britney. |
| **Justin Timberlake** (Britney's ex-boyfriend 1998–2002) | Public relationship (external record). | 29 docs; incidental: David Copperfield concert email (EFTA01248431), marketing newsletters, trivia (EFTA00382725), Fandango/Spotify. | **No.** No substantive Epstein contact located. |
| **Christina Aguilera** (peer) | Public peer; no close association shown. | 15 docs; incidental: playlist email to Epstein (EFTA01774538), Epstein's Nov 2010 name list (EFTA02413508), conference program bio, newsletters. | **No.** Incidental only. |

### 6.3 Dr. Beard and other names in the same notes

**Dr. Beard** appears in the same phone-message/handwritten note family as the victim “Britney” (e.g., EFTA01333310; DOJ-OGR-00032925, -00032946, -00032958, -00032922; EFTA01333245; EFTA02729157). The 2.9M-page index returns **7 documents / 8 pages** for “Dr. Beard”. Nothing found links Dr. Beard to Britney Spears or her medical care; the context is the Epstein scheduling records already identified in §5.1. **Do not describe Dr. Beard as Britney Spears's physician.**

---

## 7. Counts, search log and what “115 mentions” actually reflects

Using the Epstein-data full-text API on 25 Dec 2026 (1,416,831 docs / 2,915,593 pages):

| Query | Docs | Pages | Comment |
|---|---:|---:|---|
| `"Britney Spears"` | 60 | 67 | All located references (about half incidental media/promo; 9 are the Tramo thread; 1 Caesars litigation; remainder book/legal/media/promo) |
| `"Britney"` | 137 | 186 | Includes victim-context “Britney”, promo snippets, “Britney Andrews”, adult ad, etc. |
| `"custody issue surrounding her kids"` | 8 | 8 | All copies of the Feb 2011 Tramo/Epstein thread except EFTA02029913 (redacted there) |
| `"Neonatal ICU project"` | 9 | 9 | All copies of the same thread |
| `"Neonatal ICU"` | 20 | 24 | Includes unrelated Greg Wyler 2014 emails and medical research |
| `"Britney Spears" AND Tramo` | 8 | 8 | Copies of the thread (the redacted EFTA02029913 lacks the phrase) |
| `"Britney Spears" AND "Universal Music"` | 8 | 8 | Same thread + related |
| `"Britney Spears" AND Sturges` | 1 | 1 | EFTA02416739 (14 Oct 2010) |
| `"Britney Spears" AND custody` | 6 | 6 | Copies of the Feb 2011 email |
| `"Britney Spears" AND Epstein` | 25 | 27 | Broad; includes news/book/legal docs where both names appear separately |
| `"Tom Sturges"` | 51 | 51 | Tramo-related; 1 overlaps with Britney (EFTA02416739) |
| `"Tom Sturges" AND Tramo` | 44 | 44 | Tramo emails/messages |
| `"Tom Sturges" AND "Britney Spears"` | 1 | 1 | EFTA02416739 |
| `"Mark Tramo"` | 1,104 | 1,299 | Tramo corpus |
| `"Institute for Music & Brain Science"` | 421 | 606 | Institute corpus |
| `"Tommy Mottola"` | 800 | 864 | Documented Epstein contact; independent research |
| `"Madonna"` | 274 | 317 | Broad celebrity co-mention/access records |
| `"David Blaine"` | 1,481 | 1,577 | Documented Epstein associate |
| `"Paris Hilton"` | 55 | 62 | Mostly news/media |
| `"Lindsay Lohan"` | 59 | 59 | Mostly media/modeling email |
| `"Justin Timberlake"` | 29 | 30 | Incidental |
| `"Christina Aguilera"` | 15 | 15 | Incidental |
| `"will.i.am"` | 84 | 92 | Event/conference/media mentions |
| `"Laura Wasser"` | 13 | 13 | All 2018 Women in the World Summit list copies |
| `"Jason Gallucci"` | 4 | 4 | 2002 PR emails + bio (+ Davos list) |
| `"PiranhaKid"` | 1 | 1 | Bio |
| `"Dr. Beard"` | 7 | 8 | Victim/scheduling-note context; exclude |
| Zero-hit names (family, management, legal, conservatorship, etc.) | 0 | 0 | See §6.1 |
| Flight index: person “Britney Spears” | — | 0 flights | 15,264-flight index |
| Flight index: person “Britney” | — | 0 flights | Same |

**On the viral “115 times” claim.** Social-media posts claimed Britney Spears is mentioned “115 times” in the Epstein files. Our index count is **60 documents / 67 pages containing the exact phrase “Britney Spears”**, or **137 documents / 186 pages containing “Britney”** (which includes the unrelated victim first name and other Britneys). Neither count supports a claim of “115 mentions” connected to Britney Spears, and no count of mentions establishes contact or wrongdoing. IBTimes (4 Mar 2026) likewise found the neurological-experiment narrative unsubstantiated.

The Epstein Graph page for Britney Spears shows **41 documents / 61 mentions / 19 emails / 0 flight-log appearances**; its automatic entity set wrongly includes phone-slip/victim “Britney” records and thus overstates her footprint. See §5.1.

---

## 8. What the 2016–2017 medical correspondence adds — and does not add

The continuing Tramo–Epstein relationship is important context for evaluating Tramo's credibility and access to Epstein, but it does not involve Britney Spears.

- **EFTA02459432** (Dataset 11; 3 pp.; 260,733 bytes): 29 June 2016. Tramo reports on Epstein's lumbosacral MRI (“Saw your spine last night. The anterior-posterior diameter of a normal lumbar spinal canal varies between 15 and 25 mm. At that one bad level in your lumbar spine, the AP diameter measured … mm = severe stenosis… No surprise you have Neurogenic Claudication”), discusses epidural injections and possible surgical referral; cautions he lacks all clinical data and hesitates to opine strongly. Epstein replies: “I never had an epidural shot. never, i was hoping to try,” etc.
- **EFTA02048082** (Dataset 10; 2 pp.; 146,078 bytes): 13 July 2016. Tramo reviews an EMG/NCS report (“in 2011 you almost certainly did not have severe denervation or re-innervation changes…”), does not think more EMG/NCS is needed unless a surgeon insists, discusses epidural blocks, and recommends Dr. Frank Cammisa at Hospital for Special Surgery.
- **EFTA00445027** (Dataset 9; 1 p.; 53,889 bytes): 3 Feb 2017. Tramo sends three spinal-stenosis/corticosteroid papers in response to Epstein's questions and again recommends Dr. Cammisa.
- **EFTA02048242** (Dataset 10; 2 pp.; 136,454 bytes) and **EFTA02048228** (Dataset 10; 1 p.; 19,863 bytes): 22 June 2016 — Tramo asks Epstein to send his MRI CD and electrophysiology reports; gives his IMABS address at 2220 Lynn Road, Suite 300; East River Imaging is to send the CD directly to that address; the email says “it will be $25 on Je's new black amex”.

This establishes a genuine, sustained personal-medical-advice and institutional-fundraising relationship between Tramo and Epstein. It does **not** establish a formal physician–patient relationship, and it says nothing about Britney Spears. There is no document putting Britney Spears in contact with Tramo; the single 2011 email is the only located link, and it is one-way.

---

## 9. Evidence assessment by proposition

| Proposition | Grade | Basis |
|---|---|---|
| Britney Spears's name appears in Epstein-related documents | **DOCUMENTED** | 60 docs / 67 pages exact-phrase index count; 9 copies of 2011 Tramo email plus incidental media/promo/legal docs |
| Tramo wrote to Epstein that a Universal Music contact offered to send Britney Spears the Neonatal ICU project | **DOCUMENTED** | EFTA02029913 and copies; page-image verified |
| The parenthetical “(there's a custody issue surrounding her kids)” was in the original thread | **DOCUMENTED** | 8 unredacted copies; redacted in EFTA02029913 (page image) |
| Epstein replied “You're great / Sorry for all the typos” and nothing substantive on the Britney plan | **DOCUMENTED** | EFTA00904501 |
| The “new pal at Universal Music” is Tom Sturges | **PROBABLE contextual identification** | June/Oct 2010 emails (EFTA02411116, EFTA02530296, EFTA02416739) identify Sturges as Tramo's new pal/Head of Creative; not named in the Feb 2011 email |
| Anything was actually sent to Britney Spears or received by her/representatives | **NOT ESTABLISHED** | No follow-up/transmission/recipient record in the 2.9M-page index |
| Britney Spears or her representatives communicated with Epstein or Tramo | **NOT ESTABLISHED** | None located |
| Britney Spears performed for, visited, travelled with or received money from Epstein | **NOT ESTABLISHED** | No record; flight index 0 |
| Britney Spears was “cloned” or subjected to neurological experiments | **UNSUPPORTED / FALSE** | No such text in the emails; project was a neonatal-ICU auditory-enrichment research proposal; fact-checkers concur |
| Britney's family, managers, business managers or lawyers had Epstein contact | **NO RECORD LOCATED** | Exact-name searches zero in 2.9M-page index (bounded negative) |
| Tom Sturges, Jason Gallucci, David Blaine, Madonna, Tommy Mottola, will.i.am, Laura Wasser have independent Epstein-orbit records | **DOCUMENTED in part** | See §6.2; none connects Britney to Epstein |
| The victim “Britney” in phone slips/deposition is Britney Spears | **FALSE** | EFTA00179301; EFTA02780292; EFTA01333310 context |

---

## 10. Open leads and next steps

See `PRIORITY_RESEARCH_QUEUE.md` for the detailed list. The highest-value next steps:

1. **Universal Music Publishing / Tom Sturges records (2009–2013):** determine whether the “Neonatal ICU project” was ever sent to Britney Spears's publisher/management; check UMPG correspondence, internal records or testimonies; search for any Britney-side acknowledgment. Do not contact private individuals.
2. **Florida Science Foundation '09 submission:** locate the original Neonatal ICU project submission and any recipient list. EFTA00296820 is the Jeffrey Epstein Foundation version; the '09 Florida Science Foundation version is not yet pinned.
3. **IMABS governance/funding files:** board minutes/membership for Tom Sturges; use of the $25k (2011) and $100k (2017) institute funds; any conversion of the Neonatal ICU project into a funded program (reporting says it never happened).
4. **Redaction provenance:** why EFTA02029913 redacts the custody parenthetical while eight other copies disclose it. Obtain DOJ redaction logs/justifications for this record family.
5. **Corpus gaps:** search handwritten/unindexed pages, non-text attachments (Tramo's CV and “attached picture”), and mirror variants for additional “Britney” mentions; confirm the nine-copy duplicate map.
6. **Orbit checks with no hits:** any legal discovery or non-public production could contain names absent from the 2.9M-page public index; current results are bounded negatives only.
7. **Viral claims:** continue to treat “cloned”/“neurological experiments” as debunked unless a primary record emerges; do not amplify anonymous claims about Lou Taylor/Tri Star.

---

## 11. Bottom line

The released Epstein files connect **Mark Tramo to Jeffrey Epstein** deeply and repeatedly — funding, medical advice, institute-building and personal correspondence. They connect **Britney Spears to that relationship only as a name in one February 2011 fundraising email**: Tramo told Epstein that his new Universal Music contact had offered to send Britney Spears his neonatal-ICU music research project, parenthetically noting a custody issue. Epstein replied “You're great.” No record shows that anything was sent, that Britney or her representatives knew Epstein or Tramo, that money moved to or from her, or that she participated in any project. The people around her who do appear in Epstein's records — Sturges, Blaine, Madonna, Mottola, Gallucci, will.i.am, Wasser, and others — are independent orbit/co-mention nodes whose records do not establish an Epstein–Britney bridge. Her family, managers, business managers, lawyers and conservatorship personnel return **zero** exact-name hits in the 2.9-million-page public index. The “cloned” and “neurological experiments” stories are unsupported.

*Prepared from public records; corrections welcome if original documents or lawful disclosure change the picture.*
