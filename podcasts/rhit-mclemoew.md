# Podcast Candidates for Lab 1 (rhit-mclemoew)

Two talk shows: a daily Nashville sports radio show and a small comedy podcast. Both are audio only, so we'd transcribe them with Whisper.

Checked on 2026-12-03 by downloading each show's RSS feed (episode counts, durations, `<podcast:transcript>` tags).

---

## 1. DMase, Vingan & Daunic

- **Link:** https://podcasts.apple.com/us/podcast/dmase-vingan-daunic/id1486687590 (station: http://thegamenashville.com)
- **RSS feed:** https://audioboom.com/channels/5008648.rss
- **Hosts:** Derrick Mason (former Titans receiver), Adam Vingan (reporter), and Willy Daunic (Predators TV play-by-play). Produced by 102.5 The Game in Nashville.
- **Why it's interesting to search:** It's a daily radio show split into hour-long segments, covering the Titans, Predators, Vanderbilt, and the SEC. The same storylines carry through hundreds of episodes, so we could ask questions across time: "How did the hosts' opinion of the Titans' quarterback change over the season?" or "What did guests predict about the draft, and were they right?" Interviews with national reporters and coaches add variety.
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, so we'd transcribe the MP3s with Whisper.
- **Episode count:** **500 episodes** in the feed (May 12 to Dec 3, 2026), about **341 hours** of audio. Episode numbers are in the 700s, so the show is older than that. The feed only keeps the newest 500.
- **Whisper cost:** 341 hours at 17× realtime (Dr. Fisher's number) is about **20 hours** of Whisper. We could start with a subset, such as about 150 episodes (about 6 hours).

## 2. HUSTLERS DYNASTY

- **Link:** https://open.spotify.com/show/5j3qGmg6H7AVplO269xRte
- **RSS feed:** https://anchor.fm/s/a00998cc/podcast/rss
- **About:** A **comedy podcast**. It's an unscripted, irreverent hangout show where the hosts and friends riff, do bits, and joke around. It calls itself "The Premiere Podcast for the New Century of American Humiliation." Episodes 1 to 27 were posted as "goomba podcast." It was renamed HUSTLERS DYNASTY at #28.
- **Why it's interesting to search:** Comedic conversations about pop culture, video games, cartoons, and movies. Casual, slang-heavy, sarcastic speech is a hard test for search and question answering. Can it find the right moment when nobody speaks "on topic"? Can it tell a joke from a real claim? Questions like "Which episodes talk about video games?" or "What running jokes come back across episodes?"
- **Transcript source and format:** **Audio only.** The feed has no `<podcast:transcript>` tags, so we'd use Whisper.
- **Episode count:** **61 episodes** in the feed (Sep 2021 to Jan 2026), about **72 hours** of audio. The newest episode is from January 29, 2026, so the show may be inactive.
- **Whisper cost:** About **4 to 5 hours** of Whisper for the whole show, an easy single overnight run.

---

### Note for the team

Both of my picks are audio only, so they'd fill the "audio only, transcribe with Whisper" part of Lab 1. We'll need caption-file shows from elsewhere. HUSTLERS DYNASTY is small (61 episodes), so it's cheap to add but won't contribute much toward "hundreds of episodes." DMase, Vingan & Daunic has enough episodes to carry that part.
