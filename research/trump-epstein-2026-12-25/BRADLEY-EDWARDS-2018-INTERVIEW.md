# Bradley Edwards 2018 interview — located video and machine transcript (25 December 2026)

**Status:** Source-location and transcript review; not a finding on abuse or on any party's credibility.

**Source located:** Derrick Broze, “Attorney Bradley Edwards Explains the Latest on Jeffrey Epstein’s Prosecution,” *The Conscious Resistance Network*, **5 December 2018**: `https://theconsciousresistance.com/attorney-bradley-edwards-epstein/`. The article embeds a video now hosted on VoluntaryTube: watch page `https://voluntarytube.com/videos/watch/539c1db0-c306-48ee-a70a-6e6eab806ef8` (embed UUID `539c1db0-c306-48ee-a70a-6e6eab806ef8`). VoluntaryTube/PeerTube API metadata: duration **503 seconds (8:23)**; 720p and 480p MP4 files; caption API returned no captions; repost `publishedAt` **2023-12-27**. The article itself carries only a short summary. Daily Caller (2 January 2024) and Newsweek (3 January 2024) quote the same favorable passage.

**Method and limits.** The 480p MP4 was fetched from the public URL (`https://voluntarytube.com/static/web-videos/539c1db0-c306-48ee-a70a-6e6eab806ef8-480.mp4`), its audio extracted to mono 16 kHz PCM WAV, and transcribed locally on 25 December 2026 with `faster-whisper` (`small.en`, CPU int8, VAD enabled, word timestamps). The result is a **machine transcript, not a verbatim or official transcript**; it has not yet been manually checked against the audio, timestamps are approximate, and a few passages have overlapping speech. The video/audio files are not redistributed in this repository.

- Audio WAV: 16,119,886 bytes; SHA-256 `8f697e3fa1f46cef73685b19143cf6be21f0cc0d0b61a4be3230a824cdd41f61`.
- Local machine transcript (`.txt`): 10,377 bytes; SHA-256 `2415f33a5275c7519c99736e071a0e5c36b22632e4158918b0b0187fb3412be8`.
- Local transcript with word timestamps (`.json`): SHA-256 `f7b17568b0da2040da9b4895fb94582f29b12de2570d8e6c470013fee79746f5`.

## 1. The 2009 cooperation passage (approx. 5:39–6:21; 338.9–380.9 s)

After being asked about other allegations involving Trump (not reproduced here), Edwards said, according to the machine transcript:

> “nothing at all. The only thing that I can say about President Trump is that he is the only person who in 2009, when I served a lot of [subpoenas on] people or at least gave notice to some pretty connected people that I was going to [ask] … he is the only person who picked up the phone and said, ‘Let’s just talk. I’ll give you as much time as you want. I’ll tell you what you need to know.’ And was very helpful in the information that he gave and gave no indication whatsoever that he was involved in anything untoward whatsoever, but had good information that checked out, and that helped us and that we didn’t have to take a deposition of him.”

This corresponds to—and adds to—the 2019 news-roundup excerpt in `EFTA00043963` pp.168, 201. The DOJ excerpt contains the “only person who picked up the phone” sentence; the video/transcript adds the “very helpful,” “no indication whatsoever,” “good information that checked out,” and “didn’t have to take a deposition” lines reported by Daily Caller and Newsweek. The bracketed words above are editorial clarifications of disfluencies in the machine transcript; verify exact wording against the audio before quoting verbatim. This is a favorable **attributed statement** by Edwards, not independent corroboration or a complete exoneration.

## 2. The Mar-a-Lago ban rumor (approx. 6:21–6:52; 380.9–412.5 s)

The interviewer then asked whether there was truth to James Patterson’s claim that Trump kicked Epstein out of Mar-a-Lago. The machine transcript records Edwards:

> “I’ve definitely heard that. I definitely heard that. I don’t know that it was Trump himself as opposed to a manager there. … I’ve heard the rumor that Epstein was kicked out of there for allegedly trying to pick up somebody’s daughter or something like that, but I think I did chase that down as far as I could and never was able to confirm it, but I heard it. … I’m on the same boat with that.”

**Why this matters.** Edwards had heard a ban/“member’s daughter” rumor and says he tried to verify it but **could not confirm it**; he also did not know whether the action was Trump’s personally or a manager’s. This is relevant context for:

- his **30 July 2009** email in the Dargan–Edwards thread (“Thank you. We have our answer then … a no comment from Trump. He’s banned … we will get the official word”), which shows Edwards himself had not yet confirmed a ban; and
- the **14 October 2009** Goldberger–Garten email (`EFTA00740636`/`EFTA00740637`; see `2009-EMAIL-AND-MARALAGO-BAN.md`), in which Epstein’s lawyer records that “Brad had also previously talked to manager of Mar-a-Lago” and that the manager confirmed Epstein was “never asked to leave.” The 2018 interview does not mention Goldberger or identify the manager by name, and it is a recollection nine years later; it does not establish what the manager told Edwards.

Read together, these are attributed recollections and lawyer summaries—not a resolution of whether any ban, spa-access restriction, or membership closure occurred. The 2020/2025 reporting conflicts are set out in `2009-EMAIL-AND-MARALAGO-BAN.md` §3.

## 3. Verification still needed

1. Manually check the machine transcript against the audio, especially the 338–413 s segments; correct names, bracketed words and punctuation.
2. Verify that the VoluntaryTube repost (published 2023-12-27) is the same video embedded in the 5 December 2018 article; seek an archived capture of the original DTube/embed and compare duration/audio.
3. Compare the 2009 cooperation passage with the complete `EFTA00043963` pages and any earlier/later Edwards statements (including his 2020 book *Relentless Pursuit*, extracts reported by Mail on Sunday) before treating the 2018 wording as settled.
4. Preserve the source URL, video metadata, audio hash and transcript; do not redistribute the full video/audio in the repository.
