# Podcast Candidates for Lab 1 (John-p-Webster)

Two long-running interview shows. One has captions for most episodes. The other is mostly audio only, so we'd transcribe it with Whisper.

Checked on 2026-12-03 by downloading each show's RSS feed (episode counts, durations, `<podcast:transcript>` tags), opening transcript pages, and listing YouTube captions with `yt-dlp --list-subs`. Episode counts and hours re-checked against the feeds on 2026-12-04.

---

## 1. Lex Fridman Podcast

- **Link:** https://lexfridman.com/podcast/ ([Apple Podcasts](https://podcasts.apple.com/us/podcast/lex-fridman-podcast/id1434243584), [YouTube](https://www.youtube.com/@lexfridman))
- **RSS feed:** https://lexfridman.com/feed/podcast/
- **Host:** Lex Fridman
- **Why it's interesting to search:** Very long conversations (about 2.6 hours on average) with AI researchers, physicists, programmers, historians, and political figures. The same big topics, like AGI timelines, consciousness, open-source AI, and war, come up with dozens of different guests over 8 years. That supports questions like "How have guests' predictions about AGI changed since 2019?" or "Which guests disagree with Yann LeCun about large language models, and why?"
- **Transcript source and format:**
  - **YouTube caption files (`.vtt`/`.srt`)**, downloadable with `yt-dlp`. I checked two episodes: the newest (#506) has human-made English subtitles, and an older one (#150, Michael Malice) has only YouTube's automatic captions, which are lower quality. Episodes are posted on YouTube, so captions should exist for nearly all of them, but we should spot-check the earliest ones.
  - **Official text transcripts** on lexfridman.com for **about 125 episodes**, mostly recent ones (#245 to #506, with gaps). They are HTML pages with timestamps, for example https://lexfridman.com/adam-frank-transcript. The feed links them, so they're easy to find.
  - Audio (MP3) is in the RSS feed if we'd rather run Whisper.
- **Episode count:** **506 episodes** in the feed (August 2018 to December 2026), about **1,330 hours** of audio. 432 are numbered, from #72 to #506. That range has 435 numbers, but #84, #98, and #100 aren't in the feed. The other 74 are early episodes from when it was the "Artificial Intelligence Podcast", plus a few solo and AMA episodes.
- **Cost to add:** Free. Official transcripts and YouTube captions mean no Whisper time. The big cost is size: some episodes run 4 to 5 hours, so we'd chunk carefully.

## 2. How I Built This with Guy Raz

- **Link:** https://www.npr.org/podcasts/510313/how-i-built-this ([Apple Podcasts](https://podcasts.apple.com/us/podcast/how-i-built-this-with-guy-raz/id1150510297))
- **RSS feed:** https://feeds.megaphone.fm/VMP2035168248
- **Host:** Guy Raz. Made by NPR from 2016. In September 2026 Guy Raz bought the show from NPR and partnered with Vox Media ([Vox Media announcement](https://www.voxmedia.com/2026/09/29/how-i-built-this-partners-with-vox-media-for-ambitious-new-chapter)).
- **Why it's interesting to search:** Founders tell the story of how they built companies like Spanx, Airbnb, Instagram, Clif Bar, and NVIDIA. Every episode follows a similar arc (the idea, early money, a near-failure, the turning point), so questions across episodes work well: "Which founders almost ran out of money, and what saved them?" or "How did founders get their first big retail deal?" It's a very different domain from Lex, which would make our search tool more interesting to test.
- **Transcript source and format:**
  - **Mostly audio only.** The feed has no `<podcast:transcript>` tags, so we'd transcribe the MP3s with Whisper.
  - Older NPR-era episodes have a **Transcript** link on their npr.org pages (for example, the [2016 archive](https://www.npr.org/series/490248027/how-i-built-this/archive?date=9-30-2016)). But npr.org returned `403 Forbidden` to my script, so scraping them isn't easy. Whisper is the reliable path.
- **Episode count:** **892 episodes** in the feed (September 2016 to December 2026), about **843 hours** of audio (about 0.94 hours per episode). About 127 of them are reruns (titles end in a year, like "(2019)"), and 131 are "Advice Line" episodes, where past guests answer listeners' business questions. Advice Line episodes aren't short (41 to 61 minutes, about 111 hours in total), but they aren't founder stories, so they're a poor fit for cross-episode questions.
- **Whisper cost:** All numbers use 17× realtime (Dr. Fisher's number).
  - Skipping reruns and Advice Line (2 episodes are both) leaves 636 episodes and about 613 hours. 77 of those are under 30 minutes, mostly the 2020–21 "How I Built Resilience" series (49), plus "Live From The HIBT Summit" clips and bonus episodes. Dropping them leaves **559 full-length founder interviews**, about **583 hours**, or 1.04 hours each.
  - All 559: 583 hr / 17 = **about 34 hours** of Whisper. That's too much for one night.
  - A subset of 150: 150 × 1.04 hr = 156 hr, and 156 / 17 = **about 9.2 hours** of Whisper. The newest 150 interviews (January 2024 to December 2026) run longer: 177 hr / 17 = **about 10.4 hours**. Either fits one long overnight run.

---

### Note for the team

Lex probably has YouTube captions for most of its 500+ episodes (we spot-checked 2), so it needs no Whisper time. We'd use the ~125 official transcripts (#245 to #506) as the higher-quality set and fall back to YouTube captions for the rest, since many older episodes only have auto-captions. Paired with an audio-only show like How I Built This (or aadev151's Chat With Traders), we'd meet Lab 1's "some captions, some audio only" requirement.
