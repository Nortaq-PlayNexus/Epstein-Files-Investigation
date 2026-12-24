# Madonna — Epstein-record trace and orbit audit (25 December 2026)

**Research date:** 25 December 2026  
**Repository base:** `main` at `185563cce2e919f8d3766afd14d3eeb8c88c4240`  
**Status:** Primary-record trace and bounded network audit. This is a source-led research report, not an allegation dossier. Inclusion, mention or co-occurrence is not evidence of contact, association, knowledge or wrongdoing.  
**Subject:** Madonna (Madonna Louise Ciccone) and people in her personal, business and entertainment orbit, tested against the released Epstein records.

---

## Executive assessment

**Finding: NO DIRECT EPSTEIN–MADONNA RELATIONSHIP ESTABLISHED.** No email sent by or addressed to Madonna, no flight record, financial record, meeting note, schedule entry, guest list or witness account located in this pass shows Madonna meeting, communicating with, travelling with, receiving money from, performing privately for, or knowingly associating with Jeffrey Epstein or Ghislaine Maxwell. No document shows that Madonna knew Epstein was trying to attend her party, or that Epstein or his associates had a relationship with her.

**What does exist is a recurring Madonna-adjacent orbit in Epstein's records.** Unlike a pure false positive, several independent threads place Madonna, her events, her manager or her output in or near Epstein's correspondence:

1. **24–25 February 2013 — attempted entry to Madonna's Oscar-night party.** Boris Nikolic asked Epstein how to get in. Epstein pointed him to Ian Osborne, who contacted "Guy's assistant" and emailed "Guy" (in context Madonna's manager Guy Oseary; the email gives only "Guy"). Osborne reported that the list was closed, that "Madonna has to approve it", and that only a response from Guy would make it possible; he was "not especially optimistic." Separately, Peggy Siegal emailed Epstein "Just walking into Madonna's." **The record does not show that Madonna or Guy Oseary knew of Epstein's request, that anyone in Epstein's party got in, or that Madonna "rejected" Epstein personally.** A RadarOnline headline later framed the thread as "Madonna Refused to Welcome" Epstein; that is a secondary interpretation, not what the emails say.
2. **22 October 2012 — a woman sent to "Madonna's concert" VIP lounge.** A correspondent asked Epstein whether she could take a woman to "Madonna's concert to VIP lounge with VIP people"; Epstein replied that the woman should come to him "after work and casting" and he would "deliver her" to the correspondent. The thread shows a real, operational Epstein-side transport arrangement ending at a Madonna concert VIP lounge. **It does not show Madonna's or her management's knowledge, who supplied the access, or whether the woman attended.** The venue is not named, the private woman is not identified here, and the date does not match any New York date on the public 2012 MDNA Tour schedule; the specific event remains unresolved.
3. **20 August 2011 — Ian Osborne's claim of advising Madonna.** In an email to Epstein about Guy Ritchie, Osborne wrote: "He knows exactly who I am because I advised Madonna on the other side during a very contentious period." That is Osborne's claim, not independently confirmed in the records; the surrounding context is Osborne's and Epstein's discussion of Guy Ritchie. Independent reporting places Osborne, then 19, as one of the listed producers of the London production of *Jesus Hopped the 'A' Train* alongside Madonna (2002). **This is the strongest documented Madonna-to-Epstein-adjacent-person overlap, but it is a link to Osborne, not to Epstein.**
4. **2011 Venice Film Festival — invitations, not attendance.** Peggy Siegal invited Epstein to George Clooney's opening night on 31 August 2011, noting Madonna's *W.E.* would screen. Epstein replied "ok", but on 1 September told Siegal he would be at Leon Black's in Southampton on the Saturday while she reported from Venice, "Now seeing Madonna's 'W.E.'". Tancredi Marchiolo sent a separate invitation to an award ceremony "with madonna." **No record shows Epstein attended or met Madonna there.**
5. **13 July 2009 — a claim about going backstage in Milan.** An unnamed correspondent wrote to Epstein that they might take a third person "to Madonna backstage... (she is doing show in Milano)." Epstein replied "10 days" and "cool!" **This is an unverified intention stated by a third party, not a confirmed backstage visit.**
6. **15 August 2016 — Deepak Chopra's dinner guest suggestion.** Chopra offered Madonna as a possible dinner guest, calling her a "close friend", while saying Madonna and Lady Gaga "hate each other." Epstein discussed the list with Chopra. **No invitation, attendance or event record follows; fact-checkers concluded the emails do not prove Madonna dined with Epstein.**
7. **27 November 2010 — Al Seckel's dinner remark.** Seckel, while corresponding with Epstein about an education proposal, wrote: "Going out now to dinner with Madonna's manager. Speak later." **No name, follow-up or confirmation of the dinner was located.**
8. **5 April 2004 — celebrity-plates fundraising pitch to Ghislaine Maxwell.** A sender seeking help raising £320,000 wrote that Madonna, Prince Charles, David Beckham and others were "all on board" for a celebrity-plates project. **This is the sender's pitch, not evidence Madonna knew Maxwell or Epstein.**

**Viral claims.** Claims that Madonna and Lady Gaga dined with Epstein in 2016, or that Madonna "was in the Epstein files" in a direct sense, are unsupported. The "Madonna" references are predominantly (i) the above orbit attempts, (ii) third-party social diaries, (iii) art-world uses of "Madonna" for the Virgin Mary, the 16th-century sculpture exchanged with artist Andres Serrano, and old-master drawings, or (iv) unrelated noise. Observador rated the 2016 "dinner" claim false; Estadão Verifica likewise characterized celebrity mentions as largely incidental and described the 2016 exchange as a guest-name suggestion, not evidence of a dinner.

**Bottom line:** Madonna appears in the Epstein records as an **event destination, a manager's client, an invitation topic, a conversational name, and a religious-art subject — not as a correspondent, friend, travel companion, payee, or confirmed associate of Epstein.**

---

## 1. Method, sources and limits

### 1.1 Sources used

1. **Original DOJ Epstein Library PDFs** downloaded directly from `justice.gov/epstein/files/...` on 25 December 2026 using the Library's public age-verification cookie, hashed with SHA-256, page-counted and text-extracted with PyMuPDF. 67 official PDFs are hashed in `SOURCE_HASHES.csv`.
2. **Epstein-data corpus API** (`https://epstein-data.com/api/corpus`): read-only full-text search over 1,416,831 documents / 2,915,593 pages. Exact-phrase counts were taken from `/count`; representative pages from `/search` and `/document`. The flight index (`/api/corpus/flights/person/...`) reports **0 flights** for Madonna, Madonna Ciccone, Madonna Louise Ciccone and Guy Oseary.
3. **Epstein Graph** (`https://api.epsteingraph.com`): independent discovery index (~1.2M documents). Its person page for `madonna` lists **128 documents / 167 mentions / 116 emails / 0 flight logs / 595 co-occurrence "connections."** Automatic entity resolution produced false merges (see §4).
4. **Existing repository research:** `research/britney-spears-epstein-2026-12-25/` (Madonna events and access attempts noted at §§5.1, 7), `research/beyonce-doj-section3-trace-2026-12-21/` (Madonna/Siegal schedule context §20.5), `SUPPLEMENTARY/Investigations/Peggy-Siegal-Epstein-Relationship-Financial-PR-Event-Audit-2026-12-19.md` (Peggy Siegal pipeline context).
5. **Public reporting for context only** (labelled secondary throughout): RadarOnline (9 Feb 2026), Music Times (11 Feb 2026), Observador fact-check (Feb 2026), Estadão Verifica (6 Mar 2026), Vanity Fair (3 Feb 2022), Artnet News (Nov 2020), Business Insider (16 May 2021), Hollywood Reporter (14 Feb 2013; 1 Sep 2011), official Madonna/Live Nation tour materials.

### 1.2 Privacy and handling

- No redactions were reversed. No private individual was contacted. No FOIA request, court filing or law-enforcement referral was made.
- Private individuals named in Epstein's email threads — including the woman in the October 2012 concert thread, "Guy's assistant", household staff and the correspondent's companion in the 2009 Milan thread — are not named in this report unless already a public business figure. Emails are quoted only to the extent needed.
- The 2013 party emails and 2012 VIP-lounge emails are treated as evidence of what Epstein's circle wrote and did, not as proof of Madonna's knowledge, endorsement or criminal conduct.
- No social-media screenshots are treated as evidence.

### 1.3 Key limitations

- DOJ's corpus is incomplete and unevenly OCRed; a zero-hit search is a **bounded negative**, not proof of non-existence in unindexed, withheld, redacted, handwritten or image-only records.
- Email collections are largely Epstein's mailbox and custodians. Madonna's, Guy Oseary's, Ian Osborne's and Peggy Siegal's own full mailboxes were not available. Absence of a Madonna reply in this corpus does not prove none exists.
- The 2013 party thread ends without a confirmed outcome. "Just got it!" from Boris Nikolic (25 Feb 2013 01:16 UTC) is ambiguous; it is not treated as proof of entry.
- The October 2012 concert thread does not name the venue. Public 2012 tour schedules place Madonna in Dallas on 21 October and Houston on 24–25 October, not New York, so the specific event is unresolved.
- Secondary reporting (including tabloid framing) is not treated as primary evidence.

---

## 2. Core cluster 1 — the 2013 Oscar-night party attempt

### 2.1 What the primary emails say

On Sunday 24 February 2013, after Elton John's annual Academy Awards viewing party, Madonna hosted a late-night Oscar party. At **23:08:33 UTC**, **Boris Nikolic** — later identified in reporting as a Bill Gates adviser and confidant, and an Epstein associate — emailed Epstein:

> "Madonna is having a big party at her house. Do you know how we could get in? It is after Elton john's / Thanks / B"

**EFTA00668282** (Dataset 9, 1 p.) preserves this message. At **23:16 UTC** Epstein forwarded/answered, copying Ian Osborne:

> "maybe ian osboure can as guy"

**EFTA01904094** (Dataset 10; also **EFTA00954839**, **EFTA00954840**, **EFTA02566824**, **EFTA01900811**). The wording is garbled; it most likely means "maybe Ian Osborne can ask Guy" (Guy Oseary, Madonna's manager), but that is an inference, not a correction of the record.

At **01:12:50 UTC on Monday 25 February 2013**, **Ian Osborne** replied to Epstein, copying Nikolic:

> "I've just spoken to Guy's assistant | ... it will be difficult this late in the day. They closed the list yesterday, as Madonna has to approve it, and only if Guy responds to the email I've sent him will it be doable. I will let you know if so, but I'm not especially optimistic at this point."

**EFTA00954839** (Dataset 9, 1 p.; parallel **EFTA01900811**, 2 pp.; **EFTA02566824**, 2 pp.; **EFTA00954840**, 2 pp.). One copy (**EFTA01900811**) prints the assistant's first name; this report does not reproduce it.

At **01:16:25 UTC**, Nikolic replied to Osborne: "Thank you! Just got it! Pls do not worry / Thank you / B." (**EFTA00954840**, p.1.) No further message from Osborne or Guy is in this thread. The most that can be said is that the attempt was **pending and pessimistic**; whether anyone got in is not established by these messages.

### 2.2 Peggy Siegal was already inside

At about the same time, **Peggy Siegal** — a New York film publicist with a long, documented Epstein relationship — emailed Epstein from the party circuit. Her message was sent at **Mon, 25 Feb 2013 00:46** (as quoted in Epstein's reply):

> "Got here Thursday. Went to Tom Ford's party... Sunday...had lunch by the pool with Bruce Weber... Went to Oscars... then governor's ball..Clooney's party, then Vanity Fair and then madonna's / **Just walking into Madonna's.** More to come. Having a ball. Peg"

Epstein replied at **13:20:11 UTC on 25 February 2013**: "great, send gary an email." Documents: **EFTA00954864** (2 pp.; primary showing Epstein's reply and Siegal's message), **EFTA01763702**, **EFTA01903549**, **EFTA02566992** (copies). These are one email with copies, not four independent witnesses.

### 2.3 What this proves — and what it does not

- **Documented:** Epstein, Nikolic and Osborne discussed gaining entry to Madonna's party; Osborne contacted Guy's assistant (Guy being Madonna's manager Guy Oseary; the email does not print his surname) and said he had emailed Guy; Osborne believed Madonna's approval and Guy's response were required; Siegal was on the guest circuit and entered the party; Epstein was told about it.
- **Not documented:** any message to or from Madonna; any reply from Guy Oseary; any confirmation that Epstein or Nikolic entered; that Madonna knew who was asking; or that Madonna personally refused Epstein.
- **Secondary framing:** RadarOnline (9 Feb 2026) headlined "Epstein Gets Rejected: Madonna Refused to Welcome Vile Pedo to Famous Bash" and reported "Madonna wanted no part of Epstein." Music Times repeated the "snubs" framing. Those headlines convert Osborne's pessimistic assessment and the closed guest list into a personal Madonna rejection. The emails do not support the personal-knowledge claim. At most, the record shows **an unsuccessful or unconfirmed attempt by Epstein's circle to get into a party whose guest list Madonna controlled**.
- **Venue detail:** the Nikolic email says "at her house"; contemporaneous Hollywood Reporter coverage (14 Feb 2013) describes "Madonna's Bash" at manager Guy Oseary's house. The difference does not affect the core finding.
- **Guy Oseary direct contact:** whole-corpus searches return 22 documents containing "Guy Oseary" — all 22 are third-party diaries, news clippings or photo captions, none an email to or from him. `"Guy Oseary" AND Epstein` returns 0; `"Guy Oseary" AND Jeffrey` returns 8, all false matches to "Jeffrey Katzenberg" in diary text. No Guy Oseary–Epstein correspondence was located.

---

## 3. Core cluster 2 — 22 October 2012 "Madonna's concert" VIP lounge

### 3.1 The sequence

Twenty-eight indexed documents (all copies/fragments of one thread) contain the phrases "take her to Madonna" and "VIP lounge" with Madonna. The core sequence:

1. **Kira D** to Epstein, 22 October 2012, 8:27:45 PM:
   > "jeffrey, dear, what time you with [name withheld] today? can I still her around 7-7.15 pm to take her to Madonna's concert to VIP lounge with VIP people?"
   **EFTA01892259** (Dataset 10, 1 p.).
2. **Epstein** replies at 21:16:18 UTC:
   > "of course,, tell her to come here after work and casting and i will deliver her to you"
   **EFTA00671557** (Dataset 9, 1 p.).
3. **Kira D** at 21:49:34 UTC:
   > "pls deliver her to my place 86 and 1st (she knows) at 7. xx"
   **EFTA00671687** (Dataset 9, 1 p.).
4. Epstein: "shes not here yet." Kira D at 22:39:19 UTC: "she said she is on the way." **EFTA00945401** (Dataset 9, 2 pp.).
5. Kira D at 22:41: "i will text her and you adress in a bit. send her there pls. we not leaving until 8 anyway... thank you again!!!" **EFTA01766199** (Dataset 10, 2 pp.).

Parallel copies: EFTA01764455, EFTA01766110, EFTA01892561, EFTA01893082, EFTA01893401, EFTA01893450, EFTA01763714, EFTA01764124, EFTA02371524, EFTA02561547, EFTA02561629, EFTA02561671, EFTA02561948, EFTA02701911, EFTA02702158, EFTA02702448, EFTA02702490, EFTA02702524, EFTA02371690, EFTA01890248, EFTA01890309, EFTA00945391, EFTA00945405. See `EVIDENCE_INDEX.md` §3.

### 3.2 Assessment

- **What the thread establishes:** Epstein was operationally involved in arranging for a woman to be brought from his location to Kira D's home at "86 and 1st" and then taken to a "VIP lounge" at "Madonna's concert." He wrote "i will deliver her to you." The last message says "we not leaving until 8."
- **What it does not establish:** who obtained the VIP access; any communication with Madonna, her manager, promoter or venue; the woman's age (none stated; "after work and casting" suggests an adult working in casting/modelling, but that is contextual, not proof); whether she attended; or any criminal conduct by Madonna. No age or minor status is stated in these documents.
- **Why the event is unresolved:** Kira D calls it "Madonna's concert" on 22 October 2012 in New York. Madonna's public 2012 MDNA Tour itinerary places her in Dallas on 21 October and Houston on 24–25 October, with Madison Square Garden on 12–13 November. No public New York concert on 22 October 2012 was located. It may have been a private, promotional or non-tour event, a venue with a Madonna-themed night, or an error in the email's date/reference; do not resolve by assumption.
- **Protective handling:** the private woman's first name appears in some copies and is withheld here. The emails are already public DOJ exhibits and can be cited by EFTA ID without repeating her name.

---

## 4. Core cluster 3 — Ian Osborne: co-producer and self-described Madonna adviser

On 20 August 2011, Ian Osborne — a British investor/communications adviser who became a significant Epstein correspondent and fixer — emailed Epstein while discussing possible European contacts and a *Newsweek*/governor's-office matter.

Epstein had asked at 11:10 UTC:

> "did i first hear your name from guy ritchie? smart people or highly competent.. no agenda"

Osborne replied at 11:24:15 UTC:

> "Possible but probably not. He knows exactly who I am because I advised Madonna on the other side during a very contentious period. Great. I will have a think and make a list on this flight. I will call tomorrow morning Paris time and we can review."

**EFTA00917313** (Dataset 9, 2 pp.). Epstein replied "be sensitive re your contact at No. 10/// talks a bit much" (**EFTA00917316**); Osborne: "Noted." (**EFTA01857208**). Copies/parallel threads: EFTA00917318, EFTA01857180, EFTA02039354, EFTA02039649. The earlier question appears in EFTA00917304 and EFTA01856954. `"Madonna" AND "Ian Osborne"` returns 9 documents: 7 this 2011 thread plus 2 from the 2013 party attempt.

**What it means.**
- Osborne's sentence is a **self-reported advisory relationship with Madonna** during what was likely the 2008 divorce/separation period (the email does not specify the matter). The email does not say what he advised, for whom, or whether Madonna would describe him as an adviser. It is not corroborated by any Madonna-side record in the corpus.
- Independent reporting supports a real prior professional overlap: Business Insider (16 May 2021) reports that Osborne, then 19, was a producer of the London production of Stephen Adly Guirgis's *Jesus Hopped the 'A' Train*, whose producers also included Madonna. That is a 2002 production credit, not proof of friendship or later contact.
- Epstein's question directly links Osborne's name to Guy Ritchie (Madonna's then ex-husband); it does not show Epstein knew Madonna.
- In 2013 Osborne was the person Epstein turned to for access to Madonna's party. His 2013 message shows he could reach Guy Oseary's assistant and had emailed Guy; it does not show Madonna was involved in the exchange.

**Grade:** B/C — documented link between Madonna and Epstein's associate Osborne; **no documented Madonna–Epstein edge**.

---

## 5. Core cluster 4 — 2011 Venice Film Festival and *W.E.*

Between 29 July and 1 September 2011, 18 indexed invitation/report copies concern the Venice Film Festival.

- On **29 July 2011**, **Peggy Siegal** wrote to Epstein (through his assistant's calendar traffic) about her Venice PR invoices and added:
  > "Jeffrey- are you aware? Maybe come to Venice and come to Clooney's opening night Aug. 31...Al Pacino being honored and Polanski's film coming as is Madonna with 'W.E' for Wallis and Edward! You would have a ball. I will get you tickets."
  **EFTA02184960** (1 p.; also EFTA02184921, EFTA00429960, EFTA02033230, EFTA00563371 etc.). Epstein replied "ok" on 29 July (**EFTA02184960**, quoting Epstein's `jeevacation1@me.com` reply), and his assistants put the invite into the calendar stream.
- On **22 August 2011**, Siegal told Epstein: "Yes, I am going to Venice on Monday night, Aug. 29th...arriving Tuesday, Aug. 30 and staying at Cipriani's...til Sept. 5 or 6th. Writing a Diary for Avenue and Huffington Post." (**EFTA01858893**, 2 pp.). Epstein asked "are you still going" (**EFTA01858105**).
- On **27 August 2011**, **Tancredi Marchiolo** invited Epstein directly: "They are giving an award to clooney wednsday in venice with madonna, etc.. Full of italian showgirls. Tasha is a friend. Want to come?" (**EFTA01858203**; parallel **EFTA01168039**). No reply from Epstein to Marchiolo was located.
- On **1 September 2011 at 03:53:12 UTC**, Epstein wrote to Siegal: "when do you get back,, i will be at Leon blacks in southhanption on sat". At 08:33:51 UTC Siegal replied: "I am in Venice. Just saw Polanski's 'Carnage'. Now seeing Madonna's 'W.E.'. Back Monday. More to come. Peg" (**EFTA01992707**, 1 p.).

**Assessment:** Siegal attended and reported on Madonna's *W.E.* screening. Epstein's own reply places his Saturday plans at Leon Black's in Southampton, not Venice; no record shows he attended the Venice opening or met Madonna. The invitations show Epstein had access to the Venice social circuit where Madonna's film premiered, **not** that he met Madonna. The Marchiolo invitation is an invitation, not proof of attendance or acquaintance.

---

## 6. Core cluster 5 — 13 July 2009 Milan backstage claim

Five indexed copies preserve a 13 July 2009 exchange:

- At **09:11:34 UTC**, an unnamed sender (redacted in all copies) replied to Epstein:
  > "I am good. / Green card get approved / Getting British residence / Might see [name redacted] today and take her with me to Madonna backstage... (she is doing show in Milano) / Lots of other news... / Are you out of jail???"
  **EFTA00772743** (Dataset 9, 1 p.); copies **EFTA00772742**, **EFTA00882703**, **EFTA01780757**, **EFTA02440055**. One unredacted copy shows a first name for the companion; it is withheld here.
- Epstein replied at 10:35:59 UTC: "10 days" and at 10:37:02 UTC: "cool!" (**EFTA00882703**, **EFTA02440055**, **EFTA00772742**).

**Assessment:** The email's date and "she is doing show in Milano" match Madonna's Sticky & Sweet Tour date at San Siro, Milan, on 14 July 2009. That corroborates the event context, not the claimed backstage access. The sender is unidentified in the released copies, the plan is hedged ("Might see"), and no follow-up or confirmation of a backstage visit appears in the corpus. It is a third-party claim to Epstein, **not evidence that Madonna invited or hosted Epstein**.

---

## 7. Core cluster 6 — 15 August 2016 Deepak Chopra dinner suggestion

On 15 August 2016, **Deepak Chopra** and Epstein exchanged emails about a possible dinner with a mix of scientists and celebrities. Epstein asked: "if your task was to bring the two most interesting people that you like to dinner, who?"

Chopra replied at 20:45:39 UTC (**EFTA00820848**):

> "Lady Gaga (she is a friend) and v smart Max Tegmark - he is interesting not extraordinary Madonna is a close friend but Gaga and she hate each other Would love to have them make peace with each other Frank Wilczek And your friend Woody Allen That would be a great dinner..."

Epstein answered "Wed ok" (**EFTA00820850**) and later "leave the scientists to me, max is a promoter" (**EFTA00820854**). Copies: EFTA00820852, EFTA01787746, EFTA02454832, EFTA02454870, EFTA02455069. `"Madonna" AND "Deepak Chopra"` returns 8 documents, all copies of this thread. No later email names Madonna as invited or attending, and no event record was located.

**Assessment:** "Madonna is a close friend" is Chopra's characterization, not independently verified here. The thread is a **guest-list brainstorm**, not a dinner. Observador (Feb 2026) rates the viral "dinner" claim false; Estadão Verifica (6 Mar 2026) similarly describes the exchange as a suggestion of names, with no evidence that Madonna (or Lady Gaga) dined with Epstein.

---

## 8. Other claims and approaches

### 8.1 Al Seckel — "dinner with Madonna's manager" (27 November 2010)

**Al Seckel** wrote to Epstein on 27 November 2010 at 01:24:06 UTC, in a thread about an education proposal and his legal dispute: "That's fine. All three documents that I sent you will be sufficient and gladly appreciated. **Going out now to dinner with Madonna's manager.** Speak later." Documents: **EFTA02417096** (4 pp.) and **EFTA00751380** (3 pp.). Only these two documents contain both "Al Seckel" and "Madonna" (`"Al Seckel"` total 1,374 docs).

The email does not name the manager. In 2010 Madonna's manager was Guy Oseary, but no receipt, follow-up, or reference to Seckel and Oseary together was located. It is a one-line social remark by an Epstein correspondent, not evidence of an Epstein–Madonna link.

### 8.2 2004 "celebrity plates" fundraising pitch to Ghislaine Maxwell

On 5 April 2004, "Jules Valdinger" (signing as Juliet Valdinger, executive assistant to Charlotte di Vita of 21st Century Leaders Ltd) emailed **Ghislaine Maxwell** with subject "SOS to Ghislaine Maxwell!" seeking help raising £320,000 against a proposed Villeroy & Boch celebrity-plates distribution deal. The email says the project had "the King of Spain, Prince Charles, Prince Harry, Archbishop Desmond Tutu, **Madonna**, David Beckham and Michael Schumacher, among others of the same calibre all on board" (**EFTA00579077**, Dataset 9, 2 pp.). It is the only document containing "celebrity plates" (`"celebrity plates"` = 1 doc; `"celebrity plates" AND Maxwell` = 1; `"celebrity plates" AND Madonna` = 1). No reply from Maxwell or evidence of Madonna's consent/participation was located.

**Assessment:** a third-party fundraising pitch naming Madonna; **not contact between Madonna and Maxwell or Epstein**.

### 8.3 Peggy Siegal diaries and 2009 Kenya joke (third-party social reportage)

Siegal sent Epstein annual Oscar, Venice and St. Barths diaries; several mention Madonna's parties, Oscar-week schedule, or social set. Representative documents: **EFTA00746142** (2010 Oscar-week schedule: "10 pm Madonna's Party (?) - TBD"), **EFTA00586250** (2011 Oscar diary: Madonna's party at Guy Oseary's home), **EFTA00635344**, **EFTA01735393**, **EFTA01992707** (2011 Venice W.E.), **EFTA00980657** (2014 St. Barths diary), **EFTA00746244** (Knightsbridge penthouse brochure: designer Paul Davies "who designed Madonna's two London homes"). These are **third-party diaries, marketing or real-estate text**; they show Siegal moved in Madonna's social orbit and reported to Epstein, not that Madonna knew Epstein.

One 18 December 2009 email from Siegal to Epstein from a Kenya trip (**EFTA02433105**) ends the travel update with an ugly joke: "Can bring a little baby back for you....or two. Boys or girls? So Madonna." This is gossip referencing Madonna's then-recent adoption, not evidence of contact; it is recorded as incidental context only.

---

## 9. False positives and excluded records

These categories account for most of the 274 full-text "Madonna" hits and the 128 Epstein Graph hits. **They must not be merged into a Madonna–Epstein network.**

1. **"Lady Madonna" / the 16th-century wooden Madonna statue (2018) — not the singer.** Twenty-five documents pair "Madonna" with artist **Andres Serrano**; all located hits concern a religious wooden sculpture. On 4 June 2018 Epstein wrote to Serrano: "I remembered that you wanted the other wooden madonna in exchange for photos. ok with me" (**EFTA01039957**). On 8 June Epstein wrote "1 madonna on the way..." (**EFTA01037957**; **EFTA01038335**). Staff threaded delivery of the "Madonna statue" to Serrano (**EFTA02247684**, **EFTA02248067**, **EFTA02248102**, **EFTA02249357**, **EFTA02639958**, **EFTA00476294**); one email asks "Is this Lady Madonna?" and Epstein confirms "Yes." Vanity Fair (3 Feb 2022) and Artnet News (Nov 2020) report the object was a **16th-century religious Madonna statue** (part of a pair with a St. John) that Epstein bought in 1995 and gave Serrano in 2018 in exchange for a portrait of Epstein, shot in April 2019. This is an Epstein–Serrano art relationship; **it has no connection to Madonna the singer**.
2. **"Madlena" / "Magdalena" / "Malena" — a different person.** Epstein Graph merges these into "Madonna." Examples: EFTA00693614, EFTA00693617, EFTA00998246, EFTA02590006 concern a private friend called "Madlena" in 2014 social emails. Not Madonna.
3. **United States v. Madonna, 17 Cr. 89 (CS) — a case caption.** EFTA00027031, EFTA00100324, EFTA00103609 (and EFTA00030148) are 2019 DOJ/defense counsel emails citing a prior criminal case as a template for a disclosure cover letter. Not Madonna the singer.
4. **Religious art / old-master drawings and appraisals.** "Madonna and Child" and "Madonna" appear as artwork titles in art-appraisal schedules and catalogues (e.g., EFTA00592228, EFTA00592858, EFTA00592903, EFTA01113389, EFTA02713979). These are not references to the singer.
5. **Newsletters, marketing and sidebars.** Jango promotional emails list Madonna among catalogue artists (EFTA00773918, EFTA01870797, EFTA01876166, EFTA01879835, EFTA01890411, EFTA02445397); Flipboard, LinkedIn, Fleur du Mal, Daily Mail sidebars, HuffPost tipping article, Ticketmaster listings, song-lyric lists and MySpace/Amazon/news pages are incidental.
6. **Generic phrase / other people.** "Madonna" as a religious/whore trope, "Santa Madonna" exclamation in private chats, "Madonna's manager" in a 2011 gossip context, "Madonna" as a track/art-object name. A 2019 chat (EFTA01617159) and 2018 email (EFTA02524520) contain "Santa Madonna" as an exclamation and are not singer references; they are excluded and not reproduced.
7. **Redacted personal photographs with a "Madonna" sign.** EFTA01235273 and EFTA01235415 are photo pages whose OCR reads only "MADONNA" from background signage; faces are redacted. They are excluded from this report and not reproduced; no contact inference.
8. **"Madonna" in victim/witness or wholly unrelated context.** Excluded without reproduction.

---

## 10. Orbit audit — people around Madonna with independent Epstein-record footprints

This section tests whether any person close to Madonna supplies a credible bridge to Epstein. **Grades** follow `NETWORK_MAP.md`: A = direct primary record; B = documented association, specific edge unverified; C = third-party claim/proposed plan; D = co-mention only; X = false positive.

| Person / entity | Relationship to Madonna | Independent Epstein-record footprint | Bridge to Madonna? | Grade |
|---|---|---|---|---|
| **Ian Osborne** | Co-producer (2002 London play *Jesus Hopped the 'A' Train*) per Business Insider; self-described adviser to Madonna during "very contentious period" (2011 email) | Direct Epstein correspondent/fixer; 2,672 docs containing name; 4 flight-index records (2012–13); 2013 party access broker | Claims prior advisory tie; attempted to get Epstein/Nikolic into Madonna party via Guy's assistant. **No evidence he introduced Madonna to Epstein.** | B/C |
| **Peggy Siegal** | Publicist/social chronicler in Madonna's event orbit; attended Madonna's 2013 party and Venice *W.E.* screening; invited Epstein to Venice | Direct Epstein publicist/fixer; 7,623 docs; paid PR invoices (2011), long-running diary emails | Social pipeline; no record she introduced Madonna to Epstein or sent Epstein's request to Madonna. | B/C |
| **Guy Oseary** | Madonna's manager (longtime; public reporting) | **22 docs total, all third-party diaries/news/photo captions; 0 docs with "Epstein"; 0 flights.** In 2013 Osborne said he contacted Guy's assistant and had emailed Guy; no Guy email located. | Named target of 2013 access attempt; **no Epstein contact established**. | C/D |
| **Boris Nikolic** | None shown; acquaintance of Epstein | Close Epstein associate; 14,561 docs; initiated 2013 party entry request | Asked Epstein how to get into Madonna's party; no Madonna contact shown. | C |
| **Deepak Chopra** | None shown; calls Madonna a "close friend" (2016 email) | Epstein friend; 3,482 docs | Suggested Madonna as a possible dinner guest; no invitation/event shown. | C |
| **Al Seckel** | None shown; acquaintance of Madonna's manager? (one-line claim) | Epstein correspondent; 1,374 docs; education-project/legal thread | "Dinner with Madonna's manager" 2010; no name, receipt or follow-up. | C |
| **Andres Serrano** | None; his "Madonna" is a 16th-century religious sculpture | Direct Epstein art relationship: 378 docs; 2018–19 statue/portrait exchange; 2019 portrait | Art-world node only; **not a Madonna-singer associate**. | A (Serrano–Epstein) / X for singer |
| **Tancredi Marchiolo** | None shown | Epstein correspondent; 1,173 docs; Venice invitation | Invited Epstein to Venice event "with madonna" (2011); no attendance/contact shown. | C |
| **Guy Ritchie** | Madonna's ex-husband (2000–2008) | 15 docs total; 12 with Madonna (mostly Osborne thread + Daily Mail newspaper pages). No direct Epstein correspondence located. | Epstein asked Osborne if he knew Ritchie; Osborne's reply about Madonna. No Ritchie–Epstein edge. | D |
| **Lourdes Leon** | Madonna's daughter | 3 docs total; all Peggy Siegal diaries/news; 0 with "Epstein"; 0 flights | No Epstein contact. | D/X |
| **Elton John** | Madonna's peer; 2013 Oscar-party host before Madonna's party | 173 docs in full-text index; broad own footprint not assessed here | Only event-proximity context in 2013 thread. | D |
| **Lady Gaga, Demi Moore, Sean Penn, Harvey Weinstein, Woody Allen, Valentino** | Madonna collaborators/peers/ex-husband; various co-mentions in diaries/news | Co-mentions with Madonna mostly Peggy Siegal diaries and news sidebars (e.g., 11–21 docs each) | No primary record ties their Epstein-side contacts to Madonna. | D |
| **Rocco Ritchie, Christopher Ciccone, Carlos Leon, Freddy DeMann, Caresse Henry, Liz Rosenberg, Angela Becker, Kabbalah Centre, Raising Malawi, Semtex Films, Madonna's parents/siblings** | Family, former managers, business/charity entities | **0 exact-phrase hits** in the 2.9M-page index for each name tested (`Rocco Ritchie`, `Christopher Ciccone`, `Carlos Leon`, `Freddy DeMann`, `Caresse Henry`, `Liz Rosenberg`, `Angela Becker`, `Kabbalah Centre`, `Raising Malawi`, `Semtex Films`; `"Madonna" AND "Kabbalah"` = 0). | Bounded negative; not proof of non-existence in unindexed records. | — |

**What the orbit audit shows:** The Epstein-side people nearest to Madonna are **Ian Osborne** (co-producer/claimed adviser) and **Peggy Siegal** (social publicist who moved between Epstein's and Madonna's event worlds). Neither record shows an introduction of Madonna to Epstein. The most operationally direct Epstein–Madonna-event contact is the **October 2012 VIP-lounge transport thread**, followed by the **February 2013 party-access attempt**. Both involve Epstein's orbit using or seeking access to Madonna's events without any documented contact with Madonna herself.

---

## 11. External reporting and viral claims (secondary context)

- **RadarOnline (9 Feb 2026), "Epstein Gets Rejected: Madonna Refused to Welcome Vile Pedo to Famous Bash..."** — cites the 2013 emails, calls Osborne a "fixer" and says "it appears from emails" that he "was friends with the singer's manager, Guy Oseary," and concludes Madonna "wanted no part of Epstein." The primary emails support only: an entry request, Osborne's pessimism, closed list, Madonna approval required. They do not show Madonna knew of Epstein's request. Music Times (11 Feb 2026) repeated the "snubs" framing.
- **Observador fact-check (Feb 2026)** — rates false the claim that Lady Gaga and Madonna dined with Epstein in 2016; correctly identifies the 2016 emails as a proposed guest list. Also notes that "Madonna" is used for religious art.
- **Estadão Verifica (6 Mar 2026)** — review of celebrity mentions in the Epstein files; says many are newsletters, articles and unrelated emails; describes the "Lady Madonna" statue-to-Serrano emails and notes Boris Nikolic's party query. It reports 191 emails mentioning Madonna; exact count depends on index/definition (this report uses 274 documents across all document types, including clippings/art catalogues).
- **Vanity Fair (3 Feb 2022) / Artnet News (Nov 2020)** — Serrano's account: 16th-century Madonna statue purchased by Epstein in 1995, traded to Serrano in 2018 for a portrait; portrait shot April 2019. Confirms the "Lady Madonna" emails are religious art, not the singer.
- **Business Insider (16 May 2021)** — Ian Osborne was a producer of the London production of *Jesus Hopped the 'A' Train* alongside Madonna; later Epstein correspondence is documented in the primary record.
- **Hollywood Reporter (14 Feb 2013; 1 Sep 2011)** — Madonna's 2013 Oscar party at Guy Oseary's home; *W.E.* Venice premiere on 1 September 2011.
- **Official tour schedules (Madonna.com / Live Nation / public concert listings)** — Sticky & Sweet Milan show 14 July 2009; MDNA Tour dates 21 Oct (Dallas), 24–25 Oct (Houston), 12–13 Nov (Madison Square Garden), no New York show on 22 Oct 2012.

---

## 12. Open questions and recommended next steps

See `PRIORITY_RESEARCH_QUEUE.md` for detailed steps. Highest-value open questions:

1. **Identify the 22 October 2012 "Madonna's concert" event and VIP-lounge access chain.** No venue is named; no public New York concert on that date located. Was it a private event, promotional appearance, non-tour show, or a venue using "Madonna" as a night name? Who supplied the VIP access, and did the woman attend? (Do not contact private individuals; route through public records/venue records.)
2. **Resolve the 2013 party outcome.** Did Boris Nikolic or Epstein enter? Search DOJ/FBI files for later emails from Nikolic/Osborne, Guy Oseary's side (public or through records custodians), and Peggy Siegal's after-party reports. Do not attribute a personal refusal to Madonna without a record.
3. **Verify Ian Osborne's "advised Madonna" claim.** What matter was "the other side during a very contentious period"? Does public reporting/legal record identify his role around the 2008 Madonna–Guy Ritchie separation/divorce? Does any Osborne correspondence separately describe interactions with Madonna or Guy Oseary?
4. **Peggy Siegal pipeline and Venice 2011.** Confirm who paid for Siegal's Venice trip, whether Epstein was billed, and whether any ticket was actually bought for him; reconcile with his Southampton message. Existing repo audit already covers the Siegal–Epstein relationship.
5. **Al Seckel dinner and celebrity plates pitch.** Identify the manager at Seckel's dinner (not named in email) and locate any follow-up; locate any Maxwell response or 21st Century Leaders project record naming Madonna.
6. **Check unindexed/withheld records** for Madonna/Guy Oseary/Ian Osborne/Peggy Siegal names through official channels only.

---

## 13. Handling statement

No redactions were reversed; no private individuals were contacted; no complaints, filings or referrals were submitted. Private individuals — including the woman referenced in the October 2012 thread, the redacted Milan correspondent/companion, and the assistant named in one 2013 copy — are not identified in this report. Every quote is taken from an official DOJ PDF or an API page mirror of the released document; secondary reporting is labelled as such and not treated as proof of underlying facts.
