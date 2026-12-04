# Podcast Candidates for Lab 1 (rhit-mclemoew)

Two talk shows: a daily Nashville sports radio show and a small comedy podcast. Both are audio only, so we'd transcribe them with Whisper.

Checked on 2026-12-03 by downloading each show's RSS feed (episode counts, durations, `<podcast:transcript>` tags). Rechecked 2026-12-04 to sort DMase episodes by type.

---

## 1. DMase, Vingan & Daunic

- **Link:** https://podcasts.apple.com/us/podcast/dmase-vingan-daunic/id1486687590 (station: http://thegamenashville.com)
- **RSS feed:** https://audioboom.com/channels/5008648.rss
- **Hosts:** Derrick Mason (former Titans receiver), Adam Vingan (reporter), and Willy Daunic (Predators TV play-by-play). Produced by 102.5 The Game in Nashville.
- **Why it's interesting to search:** It's a daily radio show split into hour-long segments, covering the Titans, Predators, Vanderbilt, and the SEC. The same storylines carry through hundreds of episodes, so we could ask questions across time: "How did the hosts' opinion of the Titans' quarterback change over the season?" or "What did guests predict about the draft, and were they right?" Interviews with national reporters and coaches add variety.
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, so we'd transcribe the MP3s with Whisper.
- **Episode count:** **500 episodes** in the feed (May 12 to Dec 3, 2026), about **341 hours** of audio. Episode numbers are in the 700s, so the show is older than that. The feed only keeps the newest 500.
- **Duplicate episodes (skip these):** The feed reposts some content. Hour segments are titled in a few formats ("Hour 2: ...", "... | Hour 3", "H2 ..."), so only about 198 titles start with "Hour N:", but about **400 episodes (~297 h)** are Hour segments. Most of the rest are repeats. I checked them by comparing the audio itself (2026-12-04, details below).
  - **Guest clips (~82, ~22 h):** 10 to 25 minutes, titled with just the guest's name, like "Mitch Light (12-3-26)" or "Trevor Matich Full Interview (11-03-26)". Each one is cut from the Hour segment posted right before it. **Skip them, with 2 exceptions (keep):**
    - "820: Trevor Matich Full Interview (06-02-26)": the Hour it came from ("818: Hour 2", only 24 min) was uploaded cut short, so ~11 min of the interview exist only in the clip.
    - "Elliotte Friedman Full Interview (09-24-26)": matches no Hour in the feed. That day's Hour 3 was never posted, so the clip is the only copy.
  - **"Full Show" episodes (6):** about 2 hours each, the day's Hours back to back.
    - **Skip 4** (08-21, #792, #777, #771): fully covered by that day's Hours 1–3.
    - **Keep "DVD 11-13 … \*FULL SHOW\*"** and skip that day's "Hour 1" and "Hour 3" instead. That day's Hour 2 (with Chad Withrow) was never posted on its own, so minutes ~45–89 of the Full Show are the only copy.
    - **Keep "785: Full Show … (05-19-26)"**: despite the name it's only 33 min and matches nothing else in the feed.
  - **Re-upload:** "883: Hour 1: Preds Strike Deal With Dallas Stars…" is the same audio as "882: Hour 1: Preds Strike With Dallas…". **Skip #883.**
  - **Checked and unique (keep):** "Hour 1: Big Jeff's Big Debut (11-03-26)" (127 min, an unusually long Hour) and "865: Hour 2" (72 min).
  - **Plan:** Skip 80 guest clips, 4 Full Shows, #883, and the 11-13 Hour 1 and Hour 3. That leaves about **413 episodes, ~309 hours**.
  - **Rule for the transcription script:** skip if the title contains "full show", or if the episode is under 30 minutes and its title has no "Hour"/"H#" marker. Then apply the exceptions above by hand (keep #820, Friedman 09-24, 11-13 Full Show and #785; skip #883 and 11-13 Hours 1 and 3).
  - *How this was checked:* I downloaded each suspect episode and the episodes posted around it, and compared 15-second windows of audio (normalized cross-correlation, ignoring near-silent stretches). A real repeat scores ~1.0 for every window, and all windows line up as one continuous piece. Unrelated audio scores ~0.05. Checked this way: 11 guest clips (Mitch Light 12-3, Conor Orr 12-2, Paul Kuharsky 11-20, Trevor Matich 11-03 and 06-02, Turron Davenport 11-02, Ross Colton 06-18, David Ubben 06-04, Elliotte Friedman 09-24, 05-21 and 05-14), all 6 Full Shows, #882/#883, and the two unusually long Hours. The remaining ~71 guest clips weren't checked one by one, but they fit the same pattern: each one's guest is named in an Hour segment posted that day.
- **Whisper cost:** 309 hours at 17× realtime (Dr. Fisher's number) is about **18 hours** of Whisper. We could start with a subset, such as the latest ~150 Hour segments (about 110 hours of audio, ~6.5 hours of Whisper).

## 2. HUSTLERS DYNASTY

- **Link:** https://open.spotify.com/show/5j3qGmg6H7AVplO269xRte
- **RSS feed:** https://anchor.fm/s/a00998cc/podcast/rss
- **About:** A **comedy podcast**. It's an unscripted, irreverent hangout show where the hosts and friends riff, do bits, and joke around. It calls itself "The Premiere Podcast for the New Century of American Humiliation." Episodes 1 to 27 were posted as "goomba podcast." It was renamed HUSTLERS DYNASTY at #28.
- **Why it's interesting to search:** Comedic conversations about pop culture, video games, cartoons, and movies. Casual, slang-heavy, sarcastic speech is a hard test for search and question answering. Can it find the right moment when nobody speaks "on topic"? Can it tell a joke from a real claim? Questions like "Which episodes talk about video games?" or "What running jokes come back across episodes?"
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, so we'd use Whisper.
- **Episode count:** **61 episodes** in the feed (Sep 2021 to Jan 2026), about **72 hours** of audio. The newest episode is from January 29, 2026, so the show may be inactive.
- **Whisper cost:** About **4 to 5 hours** of Whisper for the whole show, an easy single overnight run.
- **⚠️ Explicit content:** The RSS feed is marked `<itunes:explicit>true</itunes:explicit>`, and 13 episodes are also flagged explicit one by one. Our Lab 1 site is public and quotes transcript chunks in its answers, so explicit language could show up in a demo or for any visitor. **Treat this show as optional.** Only add it if we filter or flag explicit chunks. If we're short on time or Whisper hours, drop it. It's small and inactive, so we'd lose little.

---

### Note for the team

Both of my picks are audio only, so they'd fill the "audio only, transcribe with Whisper" part of Lab 1. We'll need caption-file shows from elsewhere. HUSTLERS DYNASTY is small (61 episodes), so it's cheap to add but won't contribute much toward "hundreds of episodes." DMase, Vingan & Daunic has enough episodes to carry that part.

**Whisper priority if time runs short:**
1. **DMase, Vingan & Daunic, Hour segments only:** start with the latest ~150 (~6.5 h of Whisper), then do the rest (~18 h total).
2. **HUSTLERS DYNASTY:** last, and only if we handle the explicit-content issue (~4 to 5 h of Whisper).
