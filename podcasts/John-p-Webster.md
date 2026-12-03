# Podcast Candidates for Lab 1 (John-p-Webster)

Two long-running interview shows. One has caption files for every episode. The other is mostly audio only, so we'd transcribe it with Whisper.

Checked on 2026-12-03 by downloading each show's RSS feed (episode counts, durations, `<podcast:transcript>` tags), opening transcript pages, and listing YouTube captions with `yt-dlp --list-subs`.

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
- **Episode count:** **506 episodes** in the feed (August 2018 to December 2026), about **1,330 hours** of audio. 432 are numbered (#72 to #506). The other 74 are early episodes from when it was the "Artificial Intelligence Podcast", plus a few solo and AMA episodes.
- **Cost to add:** Free. YouTube captions cover the episodes with no Whisper time. The big cost is size: some episodes run 4 to 5 hours, so we'd chunk carefully.

## 2. How I Built This with Guy Raz

- **Link:** https://www.npr.org/podcasts/510313/how-i-built-this ([Apple Podcasts](https://podcasts.apple.com/us/podcast/how-i-built-this-with-guy-raz/id1150510297))
- **RSS feed:** https://feeds.megaphone.fm/VMP2035168248
- **Host:** Guy Raz. Made by NPR from 2016. In September 2026 Guy Raz bought the show from NPR and partnered with Vox Media ([Vox Media announcement](https://www.voxmedia.com/2026/09/29/how-i-built-this-partners-with-vox-media-for-ambitious-new-chapter)).
- **Why it's interesting to search:** Founders tell the story of how they built companies like Spanx, Airbnb, Instagram, Clif Bar, and NVIDIA. Every episode follows a similar arc (the idea, early money, a near-failure, the turning point), so questions across episodes work well: "Which founders almost ran out of money, and what saved them?" or "How did founders get their first big retail deal?" It's a very different domain from Lex, which would make our search tool more interesting to test.
- **Transcript source and format:**
  - **Mostly audio only.** The feed has no `<podcast:transcript>` tags, so we'd transcribe the MP3s with Whisper.
  - Older NPR-era episodes have a **Transcript** link on their npr.org pages (for example, the [2016 archive](https://www.npr.org/series/490248027/how-i-built-this/archive?date=9-30-2016)). But npr.org returned `403 Forbidden` to my script, so scraping them isn't easy. Whisper is the reliable path.
- **Episode count:** **892 episodes** in the feed (September 2016 to December 2026), about **843 hours** of audio. About 127 of them are reruns (titles end in a year, like "(2019)") and about 131 are short "Advice Line" episodes.
- **Whisper cost:** Skipping reruns leaves 765 episodes and about 722 hours, which is about **42 hours** of Whisper at 17× realtime (Dr. Fisher's number). That's too much for one night, so we'd start with a subset, such as about 150 full-length founder interviews (about 1 night of Whisper).

---

### Note for the team

Lex gives us 500+ episodes with `.vtt` captions and no Whisper time. Paired with an audio-only show like How I Built This (or aadev151's Chat With Traders), we'd meet Lab 1's "some captions, some audio only" requirement.
